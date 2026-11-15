<html>
<body>
<!--StartFragment--><h1><span>Development Guide</span></h1><h2><span>1. 개발 가이드 개요</span></h2><p><span>본 문서는 OSS_SW_Programming 프로젝트의 개발 및 협업 규칙을 정의합니다.</span></p><p><span>GitHub Flow를 기반으로 브랜치 생성, 코드 수정, 커밋, Pull Request, 코드 리뷰 및 병합 과정을 일관되게 관리하는 것을 목표로 합니다.</span></p><h2><span>2. GitHub Flow 브랜치 전략</span></h2><p><span>프로젝트의 기본 브랜치는 </span><code><span>main</span></code><span>이며, 새로운 작업은 별도의 브랜치에서 수행합니다.</span></p><h3><span>브랜치 네이밍 규칙</span></h3>
유형 | 브랜치 예시 | 용도
-- | -- | --
feature | feature/week4-contributing | 새로운 기능 및 작업 추가
docs | docs/week5-guide | 문서 작성 및 수정
fix | fix/workflow-error | 오류 수정
refactor | refactor/metrics | 기존 코드 구조 개선

<p><span>커밋 메시지는 변경 목적을 명확하게 표현하도록 작성합니다.</span></p><h2><span>4. 작업 및 Pull Request 절차</span></h2><h3><span>Step 1. 작업 내용 확인</span></h3><p><span>GitHub Issues에서 작업 목적과 요구사항을 확인합니다.</span></p><h3><span>Step 2. 작업 브랜치 생성</span></h3><pre><code><span>git switch -c feature/example</span></code></pre><h3><span>Step 3. 코드 또는 문서 수정</span></h3><p><span>작업 브랜치에서 필요한 내용을 수정하고 정상 동작 여부를 확인합니다.</span></p><h3><span>Step 4. 변경 사항 커밋</span></h3><pre><code><span>git add .
git commit -m "docs: update project documentation"</span></code></pre><h3><span>Step 5. 원격 저장소에 Push</span></h3><pre><code><span>git push -u origin feature/example</span></code></pre><h3><span>Step 6. Pull Request 생성</span></h3><p><span>GitHub에서 작업 브랜치를 </span><code><span>main</span></code><span> 브랜치로 병합하기 위한 Pull Request를 생성합니다.</span></p><p><span>PR 설명에는 다음 내용을 포함하도록 합니다.</span></p><ul><li><p><span>작업 목적</span></p></li><li><p><span>주요 변경 사항</span></p></li><li><p><span>테스트 및 검증 결과</span></p></li><li><p><span>관련 Issue</span></p></li><li><p><span>리뷰 시 확인이 필요한 사항</span></p></li></ul><h3><span>Step 7. 리뷰 및 병합</span></h3><p><span>코드 리뷰 또는 변경 사항 검토를 완료한 후 Pull Request를 병합합니다.</span></p><h2><span>5. 코드 리뷰 가이드라인</span></h2><p><span>코드 리뷰는 오류를 발견하는 것뿐만 아니라 코드 품질을 높이고 지식을 공유하기 위한 과정입니다.</span></p><h3><span>리뷰어 확인 사항</span></h3><ul><li><p><span>변경 사항이 요구사항에 부합하는가?</span></p></li><li><p><span>코드 및 문서의 가독성이 적절한가?</span></p></li><li><p><span>불필요한 수정 사항은 없는가?</span></p></li><li><p><span>테스트 또는 검증이 이루어졌는가?</span></p></li><li><p><span>보안상 문제가 발생할 가능성은 없는가?</span></p></li></ul><h3><span>리뷰 시 소통 원칙</span></h3><ul><li><p><span>변경 내용에 근거하여 피드백을 작성합니다.</span></p></li><li><p><span>문제를 지적할 때 개선 방향을 함께 제시합니다.</span></p></li><li><p><span>개인이 아닌 코드와 구현 방식에 집중합니다.</span></p></li><li><p><span>논의 과정과 결정 사항을 기록합니다.</span></p></li></ul><h2><span>6. GitHub Actions 활용</span></h2><p><span>본 프로젝트에서는 GitHub Actions를 이용하여 DORA 메트릭 수집 자동화를 실습했습니다.</span></p><p><span>주요 활용 항목은 다음과 같습니다.</span></p><ul><li><p><span>Push 이벤트 기반 워크플로우 실행</span></p></li><li><p><span>수동 Workflow Dispatch 실행</span></p></li><li><p><span>Schedule 기반 주기적 실행</span></p></li><li><p><span>Python 스크립트를 이용한 메트릭 계산</span></p></li><li><p><span>Artifact를 이용한 실행 결과 저장</span></p></li></ul><p><span>워크플로우 파일은 </span><code><span>.github/workflows/</span></code><span> 경로에서 관리합니다.</span></p><h2><span>7. 비동기 협업 원칙</span></h2><p><span>프로젝트의 협업 과정은 기록과 문서 공유를 중심으로 운영합니다.</span></p><ul><li><p><span>작업 사항은 GitHub Issues에 기록합니다.</span></p></li><li><p><span>변경 사항은 Pull Request를 통해 공유합니다.</span></p></li><li><p><span>기술적 의견은 GitHub Discussions를 통해 논의할 수 있습니다.</span></p></li><li><p><span>반복적으로 발생하는 문제는 Wiki에 정리합니다.</span></p></li><li><p><span>중요한 기술적 의사결정은 ADR로 기록할 수 있습니다.</span></p></li></ul><p><span>이를 통해 다른 참여자가 실시간으로 대화하지 않더라도 작업의 배경과 진행 상황을 파악할 수 있도록 합니다.</span></p><h2><span>8. 관련 문서</span></h2><ul><li><p><a href="Home"><span>Wiki Home</span></a></p></li><li><p><a href="Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="Troubleshooting"><span>Troubleshooting</span></a></p></li><li><p><a href="https://github.com/lmlalalala/OSS_SW_Programming"><span>GitHub Repository</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Development Guide

## 1. 개발 가이드 개요

본 문서는 OSS_SW_Programming 프로젝트의 개발 및 협업 규칙을 정의합니다.

GitHub Flow를 기반으로 브랜치 생성, 코드 수정, 커밋, Pull Request, 코드 리뷰 및 병합 과정을 일관되게 관리하는 것을 목표로 합니다.

## 2. GitHub Flow 브랜치 전략

프로젝트의 기본 브랜치는 `main`이며, 새로운 작업은 별도의 브랜치에서 수행합니다.

### 브랜치 네이밍 규칙

| 유형 | 브랜치 예시 | 용도 |
|---|---|---|
| feature | feature/week4-contributing | 새로운 기능 및 작업 추가 |
| docs | docs/week5-guide | 문서 작성 및 수정 |
| fix | fix/workflow-error | 오류 수정 |
| refactor | refactor/metrics | 기존 코드 구조 개선 |

### 브랜치 생성

```bash
git switch main
git pull origin main
git switch -c docs/week5-guide
```

작업을 완료한 후 Pull Request를 통해 `main`에 병합합니다.

## 3. 커밋 메시지 규칙

프로젝트에서는 Conventional Commits 형식을 사용합니다.

**기본 형식**

`type: description`

| Type | 의미 | 예시 |
|---|---|---|
| feat | 새로운 기능 추가 | feat: add metrics dashboard |
| fix | 오류 수정 | fix: resolve workflow error |
| docs | 문서 추가 및 수정 | docs: update development guide |
| refactor | 코드 리팩토링 | refactor: simplify metrics logic |
| test | 테스트 코드 추가 및 수정 | test: add validation tests |
| ci | CI/CD 설정 변경 | ci: update github actions |

커밋 메시지는 변경 목적을 명확하게 표현하도록 작성합니다.

## 4. 작업 및 Pull Request 절차

### Step 1. 작업 내용 확인

GitHub Issues에서 작업 목적과 요구사항을 확인합니다.

### Step 2. 작업 브랜치 생성

```bash
git switch -c feature/example
```

### Step 3. 코드 또는 문서 수정

작업 브랜치에서 필요한 내용을 수정하고 정상 동작 여부를 확인합니다.

### Step 4. 변경 사항 커밋

```bash
git add .
git commit -m "docs: update project documentation"
```

### Step 5. 원격 저장소에 Push

```bash
git push -u origin feature/example
```

### Step 6. Pull Request 생성

GitHub에서 작업 브랜치를 `main` 브랜치로 병합하기 위한 Pull Request를 생성합니다.

PR 설명에는 다음 내용을 포함하도록 합니다.

- 작업 목적
- 주요 변경 사항
- 테스트 및 검증 결과
- 관련 Issue
- 리뷰 시 확인이 필요한 사항

### Step 7. 리뷰 및 병합

코드 리뷰 또는 변경 사항 검토를 완료한 후 Pull Request를 병합합니다.

## 5. 코드 리뷰 가이드라인

코드 리뷰는 오류를 발견하는 것뿐만 아니라 코드 품질을 높이고 지식을 공유하기 위한 과정입니다.

### 리뷰어 확인 사항

- 변경 사항이 요구사항에 부합하는가?
- 코드 및 문서의 가독성이 적절한가?
- 불필요한 수정 사항은 없는가?
- 테스트 또는 검증이 이루어졌는가?
- 보안상 문제가 발생할 가능성은 없는가?

### 리뷰 시 소통 원칙

- 변경 내용에 근거하여 피드백을 작성합니다.
- 문제를 지적할 때 개선 방향을 함께 제시합니다.
- 개인이 아닌 코드와 구현 방식에 집중합니다.
- 논의 과정과 결정 사항을 기록합니다.

## 6. GitHub Actions 활용

본 프로젝트에서는 GitHub Actions를 이용하여 DORA 메트릭 수집 자동화를 실습했습니다.

주요 활용 항목은 다음과 같습니다.

- Push 이벤트 기반 워크플로우 실행
- 수동 Workflow Dispatch 실행
- Schedule 기반 주기적 실행
- Python 스크립트를 이용한 메트릭 계산
- Artifact를 이용한 실행 결과 저장

워크플로우 파일은 `.github/workflows/` 경로에서 관리합니다.

## 7. 비동기 협업 원칙

프로젝트의 협업 과정은 기록과 문서 공유를 중심으로 운영합니다.

- 작업 사항은 GitHub Issues에 기록합니다.
- 변경 사항은 Pull Request를 통해 공유합니다.
- 기술적 의견은 GitHub Discussions를 통해 논의할 수 있습니다.
- 반복적으로 발생하는 문제는 Wiki에 정리합니다.
- 중요한 기술적 의사결정은 ADR로 기록할 수 있습니다.

이를 통해 다른 참여자가 실시간으로 대화하지 않더라도 작업의 배경과 진행 상황을 파악할 수 있도록 합니다.

## 8. 관련 문서

- [[Wiki Home](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Home)](Home)
- [[Getting Started](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Getting-Started)](Getting-Started)
- [[Troubleshooting](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Troubleshooting)](Troubleshooting)
- [[GitHub Repository](https://github.com/lmlalalala/OSS_SW_Programming)](https://github.com/lmlalalala/OSS_SW_Programming)