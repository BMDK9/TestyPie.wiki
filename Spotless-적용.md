# 🧇Spotless Plug in 적용

Spotless : 지정 코드 컨벤션에 부합하지 않으면 빌드가 실패하는 Plug in

### 1. 도입 배경
* 코드 포맷이 달라 불필요한 커밋(단순 줄바꿈, 띄워쓰기 등) 발생
* 타인의 코드를 읽을 때 미묘하게 리소스가 낭비됨
---

### 2. 구현
**시도 1 : Google Code Style 적용**

**결과 1 : 적용 후에도 동일한 문제 발생 지속**

**시도 2 : Spotless 적용**
```
build.Gradle

spotless {
    java {
        // 사용하지 않는 import 제거
        removeUnusedImports()
        // 구글 자바 포맷 적용
        googleJavaFormat()
        indentWithTabs(2)
        indentWithSpaces(4)
        // 공백 제거
        trimTrailingWhitespace()
        // 끝부분 New Line 처리
        endWithNewline()
    }
}
```

**결과 2 : querydsl의 q엔티티들은 매번 새로 생성되어 spotless 적용 안됨. 빌드 실패**

**시도 2 : generated 하위의 q엔티티들을 무시하도록 설정 추가**
```
build.Gradle

spotless {
    java {
        target project.fileTree(project.rootDir) {
            include '**/*.java'
            exclude 'build/generated/**/*.*'
        }
        // 사용하지 않는 import 제거
        removeUnusedImports()
        // 구글 자바 포맷 적용
        googleJavaFormat()
        indentWithTabs(2)
        indentWithSpaces(2)
        // 공백 제거
        trimTrailingWhitespace()
        // 끝부분 New Line 처리
        endWithNewline()
    }
}
```

**결과 2 : 코드 포맷팅을 강제함**
