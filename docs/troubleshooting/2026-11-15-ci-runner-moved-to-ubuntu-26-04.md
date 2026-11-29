# CI 러너가 Ubuntu 26.04 로 바뀌어 pytest 가 시험을 돌리기 전에 실패했다 (2026-11-15)

- **영역**: CI (GitHub Actions) / pytest 작업
- **고친 곳**: `.github/workflows/ci.yml` 의 pytest 작업 러너 (#561)
- **남은 일**: Playwright 가 26.04 를 지원하면 고정을 푼다 (워크플로 주석)

## 1. 무슨 일

#560 의 CI 에서 pytest 작업만 실패했다 (2026-11-14 23:58 UTC).
문서 서식 · PR 규약 · GitGuardian 은 통과했다.

실패한 단계는 시험이 아니라 그 앞의 크로미움 설치였다.

```
Error: ERROR: Playwright does not support chromium on ubuntu26.04-x64
FileNotFoundError: [Errno 2] No such file or directory: 'report.xml'
```

크로미움 설치가 실패해 시험이 한 건도 돌지 않았고, 그래서 다음 단계 (건너뜀 요약) 가 시험 결과 파일을 찾지 못했다.

## 2. 원인

워크플로가 러너를 `ubuntu-latest` 로 적어 두었는데, GitHub 이 이 이름이 가리키는 이미지를 Ubuntu 26.04 로 바꿨다.
main 의 마지막 성공은 2026-10-25 (#559) 였고 그 뒤 코드 쪽 변경은 없었다.
Playwright 가 26.04 용 크로미움을 내주지 않아 설치 단계에서 멈췄다.

코드 변경이 시험을 깨뜨린 것이 아님은 실패한 단계에서 바로 드러났다.
시험 결과 파일조차 없었기 때문이다.

## 3. 고친 것

| 작업 | 러너 | 이유 |
| --- | --- | --- |
| pytest | `ubuntu-24.04` 로 고정 | Playwright 로 크로미움을 설치한다 |
| 문서 서식 · PR 규약 | `ubuntu-latest` 그대로 | 26.04 에서도 통과했다 · 최신 이미지의 보안 갱신을 계속 받는다 |

고친 뒤 #561 의 pytest 는 24.04 러너에서 1분 37초 동안 시험을 돌려 통과했다.

## 4. 고친 뒤 다른 PR 을 다시 검사하기

#561 을 머지한 뒤 #560 을 main 기준으로 다시 검사하려 했는데, PR 화면에 「Update branch」 버튼이 없었다.
이 저장소는 그 버튼을 보이는 설정 (`allow_update_branch`) 이 꺼져 있다.

```bash
# 설정 확인
gh api repos/benidjor/bullet-in -q .allow_update_branch      # false
# 얼마나 뒤처졌나
gh api repos/benidjor/bullet-in/compare/main...<브랜치> -q .behind_by
# 버튼 대신 갱신 · main 을 병합 커밋으로 합친다 (강제 푸시 없음 · squash 머지 때 하나로 접힌다)
gh pr update-branch <PR 번호>
```

갱신 뒤 #560 의 CI 가 다시 돌아 네 작업 모두 통과했다.

## 5. 다시 생기면

- CI 가 갑자기 깨지면 실패한 **단계**부터 본다 · 설치 단계에서 멈췄으면 코드보다 러너 이미지를 의심한다
- 러너는 OS 패키지를 직접 까는 작업만 버전을 고정한다 · 나머지는 `ubuntu-latest` 로 둔다
