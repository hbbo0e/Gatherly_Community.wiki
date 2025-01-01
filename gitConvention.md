## Commit Message Structure
- 기본 커밋 메세지 구조

```
Type: Subject (관련 이슈)
본
```

## Commit Type
<html>
<body>
<!--StartFragment--><h3><strong>Git Commit Message Convention</strong></h3><h4><strong>Type 규칙</strong></h4>
Type | Description
-- | --
feat | ✨ 새로운 기능 추가
fix | 🐛 버그 수정
design | 🎨 CSS 등 사용자 UI 디자인 변경
!breaking change | ⚡️ 커다란 API 변경
!hotfix | 🚑 치명적인 버그를 긴급 수정
style | 👕 코드 포맷 변경, 세미콜론 추가 등 코드 수정이 없는 경우
refactor | 🔨 프로덕션 코드 리팩토링
comment | 📝 주석 추가 또는 변경
docs | 📚 문서 작성 또는 수정
test | ☔️ 테스트 코드 추가 및 리팩토링 (Production Code 변경 없음)
chore | 🔧 빌드 업무 수정, 패키지 매니저 구성 등 Production Code 변경 없음
rename | 🚜 파일/폴더명을 변경
remove | 🔥 파일 삭제

<!--EndFragment-->
</body>
</html>

### gitmoji
<html>
<body>
<!--StartFragment-->
Emoji | Description
-- | --
🎨 | 코드의 형식 / 구조를 개선 할 때
📰 | 새 파일을 만들 때
📝 | 사소한 코드 또는 언어를 변경할 때
🐎 | 성능을 향상시킬 때
📚 | 문서를 쓸 때
🐛 | 버그 reporting할 때, @FIXME 주석 태그 삽입
🚑 | 버그를 고칠 때
🐧 | 리눅스에서 무언가를 고칠 때
🍎 | Mac OS에서 무언가를 고칠 때
🏁 | Windows에서 무언가를 고칠 때
🔥 | 코드 또는 파일 제거할 때 , @CHANGED주석 태그와 함께
🚜 | 파일 구조를 변경할 때 . 🎨과 함께 사용
🔨 | 코드를 리팩토링 할 때
☔️ | 테스트를 추가 할 때
💚 | CI 빌드를 고칠 때
🔒 | 보안을 다룰 때
⬆️ | 종속성을 업그레이드 할 때
⬇️ | 종속성을 다운 그레이드 할 때
👕 | linter / strict / deprecation 경고를 제거 할 때
💎 | New Release
🔖 | 버전 태그
🔈 | 로깅을 추가 할 때
🔇 | 로깅을 줄일 때
✨ | 새로운 기능을 소개 할 때
⚡️ | 도입 할 때 이전 버전과 호환되지 않는 특징, @CHANGED주석 태그 사용
💡 | 새로운 아이디어, @IDEA주석 태그
🚀 | 배포 / 개발 작업 과 관련된 모든 것
🐬 | MySQL 데이터베이스 특정 (마이그레이션, 스크립트, 확장 등)
🐳 | 도커 구성
🤝 | 파일을 병합 할 때
<!--EndFragment-->
</body>
</html>


## Subject
- 제목은 50자 내외로 작성한다.
- 첫 글자는 대문자로 작성한다.

## 본문
- 72자 내외로 작성한다.
- 최대한 상세히 작성할 수록 좋다.
- 어떻게 변경했는지 보다 무엇을 왜 변경했는지 작성한다.

## 추가 사항
- 본문에서 코드 변경 사항 혹은 해결되지 않은 궁금증이 있을 경우 comment 를 작성해둔다.


