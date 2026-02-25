---

## 1. 브랜치 전략 (Git-flow)

- 우리 프로젝트는 대규모 프로젝트에 적합한 **Git-flow** 전략을 기반으로 사용

### 1-1. 주요 브랜치 구조 

| **브랜치 명** | **설명** | **생성 위치 (Parent)** |
| --- | --- | --- |
| **main** | 실제 서비스가 배포되는 가장 안정적인 브랜치 | - |
| **develop** | 기능들이 합쳐지는 개발 중심 브랜치 | main |
| **feature/** | 단위 기능을 개발하는 브랜치 (예: `feature/login`) | develop |
| **release** | 배포 전 최종 테스트 및 버그 수정 브랜치 | develop |
| **hotfix** | 배포 후 발생한 긴급 버그 수정 브랜치 | main |

### 1-2 이슈 작명 규칙

이슈 Type 표준 정의 (대문자 통일)

| Type      | 설명                              | 사용 목적                          |
|-----------|-----------------------------------|------------------------------------|
| Feature   | 새로운 기능 추가                 | 사용자 기능 구현, 기능 확장       |
| Fix       | 버그 수정                        | 동작 오류, 로직 문제 해결         |
| Refactor  | 코드 구조 개선 (기능 변화 없음)  | 가독성 향상, 유지보수성 개선      |
| Chore     | 설정, 환경, 정리 작업            | 의존성 변경, 설정 파일 수정 등    |
| Docs      | 문서 수정                        | README, 가이드, 명세서 업데이트   |
| Test      | 테스트 코드 추가/수정            | 단위/통합 테스트 작성 및 보완     |
| CI        | CI/CD 설정 변경                  | GitHub Actions 등 자동화 수정     |
| Hotfix    | 긴급 배포 수정                   | 운영 중 치명적 오류 즉시 대응     |

※ FEAT / feat / Feat 혼용 금지 → Feature로 통일

```text
기본 형식

[Type] 작업 범위 또는 기능 요약

예시
[Feature] 로그인 API 연동 구현
[Fix] 상품 상세 수량 버튼 disabled 오류 수정
```

---

### 1-3. 브랜치 작명 규칙 (Naming Convention)

브랜치 이름은 **`<브랜치 타입>/<이슈 번호 또는 작업 내용>`** 형식을 따른다.

해당 브랜치의 변경 사항을 parent branch로 보낸다.

- **feature**: 새로운 기능 추가 시 (예: `feature/43-login-feature`)
- **fix**: 일반적인 버그 수정 시 (예: `fix/105-navbar-bug`)
- **hotfix**: 긴급한 버그 해결 시 (예: `hotfix/checkout-error`)
- **chore**: 코드 정리, 설정 변경 등 사소한 작업 (예: `chore/update-eslint-rules`)
- **docs**: 문서 변경 시 (예: `docs/update-readme`)
- **test**: 테스트 코드 추가/수정 (예: `test/user-service-tests`)
- **refactor**: 코드 리팩토링 (예: `refactor/authentication-service`)
- **ci**: CI/CD 설정 변경 (예: `ci/update-github-actions`)



---

## 2. 커밋(Commit) 작성 규칙

- 변경 사항을 한눈에 파악할 수 있도록 **커밋 타입**을 명시

### 2-1. 커밋 메시지 구조

```txt
태그: 요약 내용 (Issue 번호)

- 상세 내용 1
- 상세 내용 2
```

### 2-2. 커밋 타입 종류

- **feat**: 새로운 기능 추가
- **fix**: 버그 수정
- **docs**: 문서 수정 ([README.md](http://readme.md/), 주석 등)
- **style**: 코드 스타일이나 포맷 변경 (세미콜론 누락 등)
- **refactor**: 기능 변경 없는 코드 구조 개선
- **perf**: 성능 개선
- **test**: 테스트 코드 추가 또는 수정
- **build**: 빌드 시스템 수정
- **ci**: CI 설정 수정
- **chore**: 기타 자잘한 수정
- **revert**: 이전 커밋 되돌리기

```txt
Feat: 사칙연산 더하기 기능 구현 (#12)
```

---

## 3. Pull Request (PR) 및 병합 절차

1. **작업 완료**: `feature` 브랜치에서 기능 구현을 완료합니다.
2. **PR 생성**: `develop` 브랜치를 대상으로 Pull Request를 생성합니다.
3. **코드 리뷰**: Reviewers에 팀원을 할당하여 동의를 얻습니다.
4. **Merge**: 승인 후 병합하며, 병합된 `feature` 브랜치는 반드시 삭제합니다.

### PR 내용 작성 템플릿

```txt
## 관련 이슈
- #이슈번호

## 작업 내용
- [ ] 더하기 기능 함수 작성 (`calculator.js`)
- [ ] 입력값 숫자 여부 예외 처리 추가

## 스크린샷 (선택)
(이미지가 있다면 첨부)
```

## 4. 실전 예시 (Calculator 기능 개발 흐름)

1. **브랜치 생성**: `develop`에서 `feature/add` 브랜치 생성
2. **코드 작성**: `add(a, b)` 함수 구현
3. **커밋**: `Feat: 더하기 기능 추가 (#5)` 메시지로 commit
4. **PR 생성**: `feature/add` → `develop`으로 PR을 날리고 팀원의 리뷰 받음
5. **테스트**: `release` 브랜치에서 숫자가 아닌 값이 들어오는 버그를 발견하면 수정 후 다시 `develop`에 반영
6. **배포**: 최종본을 `main` 브랜치로 합쳐 배포