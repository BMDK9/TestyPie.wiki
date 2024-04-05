# 🧇사진 이미지 Resizing
### 1. 도입 배경
* 프로필 사진의 효용 대비 많은 S3 용량 차지
---

### 2. Graphics2D vs Marvin vs AWS Lambda
>### Graphics2D
  - Java 제공 라이브러리, 결과물의 품질이 좋지 않음(이미지의 점묘화)
>### Marvin
  - 외부 라이브러리, **적당하다는 평이 많음**(적당한 구현 난이도와 적당한 품질)
>### AWS Lambda
| 장점 | 단점 |
|:---:|:---:|
| 메인 서버와 로직 분리 | S3 저장소 사용량 증가 |
| 서버리스 환경(유지 관리 필요 X) | UI 변경 시 모든 이미지 재생성 |
|  | 관리포인트 증가 |
---

### 3. Marvin 채택
1. 상황
* 최우선 고려 사항은 `시간`
  - 초심자들로 구성된 팀
  - 학습하지 않은 FE 구현이 필요한 상황
2. 채택 포인트
* Graphics2D
  - 점묘화가 심해서 제외
* Marvin
  - 적당함
* AWS Lambda
  - 프로필 이미지의 용량을 줄이기 위한 목적에 어긋남
  - 관리포인트 증가로 인한 구현 난이도 증가
---

### 4. 구현
**시도 1 : 코드 구현**
1. build.gradle dependencies 추가
```
dependencies {
    implementation 'com.github.downgoon:marvin:1.5.5'
    implementation 'com.github.downgoon:MarvinPlugins:1.5.5'
}
```
2. Resizer 코드 작성
```
  @Transactional
  public MultipartFile resizer(
      String fileName, String fileFormat, MultipartFile originalImage, int width) {

    try {
      // MultipartFile -> BufferedImage Convert
      BufferedImage image = ImageIO.read(originalImage.getInputStream());

      int originWidth = image.getWidth();
      int originHeight = image.getHeight();

      // origin 이미지가 400보다 작으면 패스
      if (originWidth < width) {
        return originalImage;
      }

      MarvinImage imageMarvin = new MarvinImage(image);

      Scale scale = new Scale();
      scale.load();
      scale.setAttribute("newWidth", width);
      scale.setAttribute("newHeight", width * originHeight / originWidth); // 비율유지를 위해 높이 유지
      scale.process(imageMarvin.clone(), imageMarvin, null, null, false);

      BufferedImage imageNoAlpha = imageMarvin.getBufferedImageNoAlpha();
      ByteArrayOutputStream baos = new ByteArrayOutputStream();
      ImageIO.write(imageNoAlpha, fileFormat, baos);
      baos.flush();

      return new CustomMultipartFile(
          fileName, fileFormat, originalImage.getContentType(), baos.toByteArray());

    } catch (IOException e) {
      throw new GlobalExceptionHandler.CustomException(ErrorCode.SELECT_IMAGE_NOT_RESIZABLE);
    }
  }
```

3. Resizing 작업 결과물을 받을 MultipartFile구현체 생성
```
public class CustomMultipartFile implements MultipartFile {

  private final String name;

  private String originalFilename;

  private String contentType;

  private final byte[] content;
  boolean isEmpty;

  public CustomMultipartFile(
      String name, String originalFilename, String contentType, byte[] content) {

    Assert.hasLength(name, "Name must not be null");
    this.name = name;
    this.originalFilename = (originalFilename != null ? originalFilename : "");
    this.contentType = contentType;
    this.content = (content != null ? content : new byte[0]);
    this.isEmpty = false;
  }

  @Override
  public String getName() {
    return this.name;
  }

  @Override
  public String getOriginalFilename() {
    return this.originalFilename;
  }

  @Override
  public String getContentType() {
    return this.contentType;
  }

  @Override
  public boolean isEmpty() {
    return (this.content.length == 0);
  }

  @Override
  public long getSize() {
    return this.content.length;
  }

  @Override
  public byte[] getBytes() throws IOException {
    return this.content;
  }

  @Override
  public InputStream getInputStream() throws IOException {
    return new ByteArrayInputStream(this.content);
  }

  @Override
  public void transferTo(File dest) throws IOException, IllegalStateException {
    FileCopyUtils.copy(this.content, dest);
  }
}
```
**결과 1 : Resizing이 잘 작동하나 파일이 커질수록 작업 속도가 느림**

**시도 2 : 프로필 사진 업로드 용량을 5MB로 제한**
```
application.properties

spring.servlet.multipart.max-file-size= 5MB
spring.servlet.multipart.max-request-size= 5MB
```

**결과 2 : 리사이징 전 용량이 5MB인 파일의 제한이 되지 않음. 하지만 일단 리사이징이 목표였기 때문에 다른 작업 시작**

