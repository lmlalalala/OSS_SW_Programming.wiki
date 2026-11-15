# Troubleshooting

## 1. 문서 개요

본 문서는 OSS_SW_Programming 프로젝트를 진행하면서 발생한 Git, GitHub 및 GitHub Actions 관련 문제와 해결 방법을 정리한 문서입니다.

실습 과정에서 경험한 오류를 중심으로 원인과 해결 절차를 기록하여, 동일한 문제가 발생했을 때 빠르게 대응할 수 있도록 작성했습니다.

## 2. Git Push 오류 (fetch first)

### 문제 상황

로컬 저장소의 변경 사항을 원격 저장소에 Push하는 과정에서 다음 오류가 발생했습니다.

```bash
! [rejected] main -> main (fetch first)
error: failed to push some refs
```

### 원인

원격 저장소에 로컬 저장소에는 없는 새로운 커밋이 존재하여 Push가 거부된 상황입니다.

### 해결 방법

먼저 원격 저장소의 변경 사항을 확인하고 로컬 브랜치에 반영합니다.

```bash
git fetch origin
git status
git pull --rebase origin main
```

충돌이 발생한 경우 충돌 파일을 수정하고 Rebase를 완료해야 합니다.

이후 다시 Push합니다.

```bash
git push origin main
```

주의: 공유 브랜치에서 `git push --force`를 무분별하게 사용하지 않습니다.

---

## 3. 브랜치 이름 불일치 오류 (src refspec)

### 문제 상황

작업 내용을 원격 저장소에 Push할 때 다음 오류가 발생했습니다.

```bash
error: src refspec docs/week4-report does not match any
error: failed to push some refs
```

### 원인

실제 작업 중인 브랜치 이름과 Push 명령어에서 지정한 브랜치 이름이 일치하지 않았습니다.

### 해결 방법

현재 브랜치를 확인합니다.

```bash
git branch --show-current
```

실제 브랜치가 `feature/week4-contributing`이라면 다음과 같이 Push합니다.

```bash
git push -u origin feature/week4-contributing
```

현재 체크아웃한 브랜치를 그대로 Push하려면 다음 명령어를 사용할 수도 있습니다.

```bash
git push -u origin HEAD
```

### 예방 방법

- Push 전에 현재 브랜치를 확인합니다.
- 브랜치 이름은 일관된 규칙으로 작성합니다.
- 존재하지 않는 브랜치 이름을 지정하지 않도록 주의합니다.

---

## 4. GitHub SSH 인증 오류

### 문제 상황

GitHub SSH 연결 과정에서 다음 오류가 발생할 수 있습니다.

```bash
Permission denied (publickey).
```

### 원인

SSH 공개키가 GitHub에 등록되지 않았거나, 로컬 환경에서 올바른 SSH 키를 사용하지 못하는 경우 발생합니다.

### 해결 방법

SSH 키 존재 여부를 확인합니다.

```bash
ls -al ~/.ssh
```

필요한 경우 새로운 SSH 키를 생성합니다.

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

공개키를 확인합니다.

```bash
cat ~/.ssh/id_ed25519.pub
```

출력된 공개키를 GitHub의 `Settings → SSH and GPG keys`에 등록합니다.

이후 연결을 확인합니다.

```bash
ssh -T git@github.com
```

주의: 개인키 파일은 외부에 공개하거나 GitHub 저장소에 업로드하지 않습니다.

---

## 5. Git 줄바꿈 경고 (LF / CRLF)

### 문제 상황

파일을 `git add`하는 과정에서 다음 경고가 발생했습니다.

```bash
warning: LF will be replaced by CRLF
```

### 원인

Windows와 Linux/macOS 환경에서 사용하는 줄바꿈 형식이 다르기 때문에 발생할 수 있는 경고입니다.

- LF: Unix/Linux 계열에서 주로 사용
- CRLF: Windows에서 주로 사용

### 해결 방법

해당 메시지는 일반적으로 오류가 아닌 경고이므로 커밋을 진행할 수 있습니다.

현재 설정을 확인하려면 다음 명령어를 사용합니다.

```bash
git config --get core.autocrlf
```

프로젝트에서 줄바꿈 형식을 통일하려면 `.gitattributes` 파일을 이용하는 방법도 있습니다.

---

## 6. GitHub Actions 실행 문제

### 문제 상황

GitHub Actions로 DORA 메트릭을 자동 수집하는 과정에서 일부 워크플로우가 실패하거나 예상대로 실행되지 않을 수 있습니다.

### 주요 확인 사항

**1. 워크플로우 파일 위치**

워크플로우는 다음 디렉터리에 위치해야 합니다.

```text
.github/workflows/
```

**2. YAML 문법**

들여쓰기, 이벤트 이름, Job 및 Step 구성이 올바른지 확인합니다.

**3. 실행 이벤트**

워크플로우에 필요한 이벤트가 정의되어 있는지 확인합니다.

```yaml
on:
  push:
  workflow_dispatch:
  schedule:
    - cron: '0 0 * * 1'
```

위 예시는 Push, 수동 실행, 매주 월요일 00:00 UTC 실행을 정의합니다.

**4. 실행 로그 확인**

GitHub 저장소의 `Actions` 탭에서 실패한 워크플로우를 선택하고, 실패한 Job과 Step의 로그를 확인합니다.

### 참고 사항

Schedule 기반 워크플로우는 기본 브랜치에 워크플로우 파일이 있어야 정상적으로 예약 실행됩니다.

예약 실행은 설정된 시간보다 지연될 수도 있습니다.

## 7. 문제 해결 시 기본 절차

오류가 발생하면 다음 절차를 따릅니다.

1. 오류 메시지와 발생 시점을 확인합니다.
2. 관련 설정과 로그를 검토합니다.
3. 오류가 발생한 원인을 분석합니다.
4. 적절한 해결 방법을 적용합니다.
5. 동일한 문제가 재발하는지 확인합니다.
6. 해결 과정을 Wiki에 기록합니다.

이를 통해 문제 해결 과정을 개인의 경험으로만 남기지 않고 프로젝트의 공동 지식으로 축적합니다.

## 8. 관련 문서

- [[Wiki Home](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Home)](Home)
- [[Getting Started](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Getting-Started)](Getting-Started)
- [[Development Guide](https://github.com/lmlalalala/OSS_SW_Programming/wiki/Development-Guide)](Development-Guide)
- [[GitHub Repository](https://github.com/lmlalalala/OSS_SW_Programming)](https://github.com/lmlalalala/OSS_SW_Programming)