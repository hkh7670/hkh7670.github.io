---
title: Ollama + qwen4 + OpenCode로 로컬 LLM 개발 환경 구축하기
author: hkh7670
date: 2026-12-27 00:00:00 +0900
categories: [AI]
tags: [Ollama, qwen4, OpenCode, LLM]
---

평소 Claude Code로 개발하면서, 비슷한 환경을 로컬 LLM으로도 만들 수 있을지 궁금했다. 그래서 Ollama로 qwen4를 실행하고 OpenCode를 연결해 터미널에서 쓰는 코딩 에이전트 환경을 만들었다.

각 도구의 역할은 다음과 같다.

| 구성 요소 | 역할 |
|---|---|
| Ollama | 모델을 내려받아 로컬에서 실행하는 서버 |
| qwen4 | 실제로 답변과 코드를 생성하는 모델 |
| OpenCode | 파일 수정, 명령 실행 등을 모델에게 맡기는 터미널 코딩 에이전트 |

모델을 연결하는 것 자체는 어렵지 않다. 다만 기본 설정으로는 컨텍스트가 부족해서, 이 부분을 맞추는 작업이 중요했다.

### 환경

- MacBook M4 Pro, 메모리 48GB
- Ollama 0.40.25
- OpenCode 2.6.7
- 모델: `qwen4:latest` (56.8B MoE, 디스크 용량 35GB)

OpenCode 설정은 V2 기준이다. 버전이 다르면 설정 키가 다를 수 있다.

### 1. Ollama 설치와 모델 준비

Homebrew로 Ollama를 설치하고 백그라운드 서비스로 실행한다.

```shell
brew install ollama
brew services start ollama
```

이어서 모델을 내려받는다. 용량이 35GB이므로 디스크 여유 공간을 먼저 확인한다.

```shell
ollama pull qwen4:latest
```

Homebrew 서비스로 실행하면 flash attention과 KV 캐시 양자화(`q8_0`)가 켜져 있다. 둘 다 긴 컨텍스트를 쓸 때 메모리 사용량을 줄이는 데 도움이 되는 설정이다.

### 2. 컨텍스트를 64K로 늘리기

qwen4가 지원하는 최대 컨텍스트는 1,048,576토큰이지만, 내 환경에서 Ollama가 모델을 띄운 기본 크기는 32,768토큰이었다.

코딩 에이전트는 시스템 프롬프트와 도구 설명, 규칙 파일까지 함께 보내기 때문에 이 크기로는 빠듯하다. 내 설정에서는 첫 요청부터 약 15,600토큰을 사용했다. [Ollama 문서](https://docs.ollama.com/context-length)에서도 코딩 도구나 에이전트에는 최소 64,000토큰을 권장한다.

그래서 `num_ctx`만 바꾼 파생 모델을 만들었다. 아래 내용을 `qwen4-64k.Modelfile`로 저장한다.

```
FROM qwen4:latest
PARAMETER num_ctx 65536
```

```shell
ollama create qwen4:64k -f qwen4-64k.Modelfile
```

`qwen4:64k`는 Ollama에 공개된 모델이 아니라 직접 붙인 이름이다. 가중치는 원본과 공유하므로 35GB를 한 번 더 차지하지 않는다.

`OLLAMA_CONTEXT_LENGTH` 환경 변수로 기본값을 바꿀 수도 있다. 하지만 이 방법은 다른 모델에도 적용되므로, 필요한 모델만 바꿀 수 있는 Modelfile을 선택했다.

모델을 한 번 실행한 뒤 적용 결과를 확인한다.

```shell
ollama run qwen4:64k "안녕"
ollama ps
```

`CONTEXT`가 65536이고 `PROCESSOR`가 `100% GPU`이면 된다. CPU로 일부가 넘어갔다면 메모리가 부족한 것이므로 컨텍스트를 줄이는 편이 낫다.

### 3. OpenCode 설치와 연결

```shell
curl -fsSL https://opencode.ai/v2/install | bash
```

전역 설정 파일인 `~/.config/opencode/opencode.json`에 모델을 등록한다.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen4:64k",
  "providers": {
    "ollama": {
      "models": {
        "qwen4:64k": {
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  },
  "compaction": {
    "auto": true
  }
}
```

- `model`: 기본으로 사용할 모델이다. 지정해 두면 `opencode`만 실행해도 이 모델을 사용한다.
- `limit`: OpenCode가 알고 있어야 할 모델의 컨텍스트와 출력 한도다.
- `compaction.auto`: 컨텍스트가 가득 차기 전에 이전 대화를 자동으로 요약한다.

여기서 헷갈리기 쉬운 부분은 `num_ctx`와 `limit.context`의 차이다.

| 설정 | 역할 |
|---|---|
| Ollama의 `num_ctx` | 모델이 실제로 사용하는 컨텍스트 크기 |
| OpenCode의 `limit.context` | 대화를 언제 압축할지 계산하는 기준 |

`limit.context`만 늘려도 실제 컨텍스트는 커지지 않는다. 따로 지정하지 않았을 때 OpenCode는 qwen4의 최대치인 약 100만 토큰을 쓸 수 있다고 알고 있었다. 두 값을 같게 맞춰야 압축이 제때 시작된다.

64K로 설정하면 약 49,500토큰에서 압축이 시작된다. 테스트 세션에서 이 지점을 넘겨 보니 자동으로 압축됐고, 앞에서 알려준 단어도 압축 후에 기억하고 있었다.

### 4. 실행하기

설정을 반영하고 프로젝트 폴더에서 실행한다.

```shell
opencode reload
cd ~/workspace/my-project
opencode
```

자주 쓰는 기능은 다음과 같다.

| 기능 | 방법 |
|---|---|
| 마지막 대화 이어서 하기 | `opencode --continue` |
| 사용할 수 있는 모델 보기 | `opencode models` |
| plan 모드로 전환 | `Shift+Tab` |

### 5. 규칙과 skill 추가하기

여기까지만 해도 사용할 수 있지만, 개발 규칙을 넣어 두면 매번 같은 설명을 반복하지 않아도 된다. `~/.config/opencode` 아래의 폴더는 이렇게 나뉜다.

| 경로 | 역할 |
|---|---|
| `rules/` | 항상 컨텍스트에 포함되는 원칙 |
| `skills/` | 모델이 필요할 때 읽는 참고 자료 |
| `agents/` | 역할별 에이전트 |
| `commands/` | `/이름`으로 실행하는 프롬프트 |

`rules/`는 폴더에 넣는 것만으로 적용되지 않는다. `opencode.json`의 `instructions`에 경로를 등록해야 한다.

```json
{
  "instructions": [
    "~/.config/opencode/rules/common/*.md",
    "~/.config/opencode/rules/java/*.md"
  ]
}
```

나는 [ECC](https://github.com/affaan-m/ECC)의 Java/Spring Boot용 rule과 skill을 OpenCode에 맞게 수정해서 넣었다. 등록한 rule은 모든 요청에 포함된다. 로컬 모델은 컨텍스트가 넉넉하지 않으므로, 꼭 필요한 원칙만 rule로 두고 긴 자료는 skill로 분리하는 편이 유리하다.

agent와 command로는 읽기 전용 코드 리뷰를 만들었다. 일부러 결함을 넣은 Spring Boot 프로젝트에서 `/code-review`를 실행해 보니, 넣어 둔 결함을 모두 찾았고 파일은 수정하지 않았다. 실행 시간은 49초에서 4분 20초 정도로 차이가 있었다.

### 6. 최종 opencode.json

앞에서 나눠 설명한 설정을 모두 합친 `~/.config/opencode/opencode.json`의 전체 내용이다.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "ollama/qwen4:64k",
  "instructions": [
    "~/.config/opencode/rules/common/*.md",
    "~/.config/opencode/rules/java/*.md"
  ],
  "providers": {
    "ollama": {
      "models": {
        "qwen4:64k": {
          "limit": {
            "context": 65536,
            "output": 16384
          },
          "body": {
            "temperature": 0.3
          }
        }
      }
    }
  },
  "compaction": {
    "auto": true
  }
}
```

앞에서 다루지 않은 `body.temperature`는 답변의 무작위성을 조절하는 값이다. qwen4의 기본값은 1인데, 한국어 답변에 한자가 섞이는 것을 줄이기 위해 0.3으로 낮췄다. `rules/`를 만들지 않았다면 `instructions`는 빼도 된다.

파일을 수정한 뒤에는 `opencode reload`로 반영한다.

### 성능 측정

| 항목 | 결과 |
|---|---|
| 생성 속도 (32K 모델) | 71 tok/s |
| 생성 속도 (64K 모델) | 53 tok/s |
| 51,245토큰 입력을 처리하는 시간 | 81초 |

각각 한 번씩 측정한 값이라 참고용으로만 보는 것이 좋다. 5만 토큰짜리 입력에서도 맨 앞에 넣어 둔 표식을 정확히 답했으므로, 앞부분이 잘리지는 않았다.

모델만 띄웠을 때는 스왑이 발생하지 않았다. 모델을 올린 상태에서 Gradle 빌드를 함께 돌렸을 때는 스왑이 약 3GB 생겼다. 컨텍스트를 더 늘리려면 IDE나 빌드가 사용할 메모리까지 생각해야 한다.

### 주의: 외부 모델이 대신 응답할 수 있다

테스트 중 가장 신경 쓰였던 부분이다. 별도로 만든 테스트 설정에서 로컬 모델을 찾지 못하자, OpenCode가 눈에 띄는 오류 없이 외부 무료 모델로 답했다.

실제로 사용하는 설정의 세션 기록에서는 Ollama 모델만 쓰인 것을 확인했다. Ollama가 꺼져 있을 때도 같은 일이 생기는지는 아직 시험하지 않았다. 그래도 코드를 외부로 보내지 않으려고 로컬 LLM을 쓰는 경우라면 중요한 문제다. 작업 전에 입력창 아래에 표시되는 모델 이름을 확인하는 편이 안전하다.

### 정리

1. Ollama를 설치하고 qwen4를 내려받는다.
2. Modelfile로 `num_ctx`를 늘린 모델을 만든다.
3. OpenCode에 모델을 등록하고 `limit.context`를 `num_ctx`와 같게 맞춘다.
4. 자동 압축을 켜고, 필요한 규칙과 skill을 추가한다.
5. 실제로 로컬 모델이 응답하고 있는지 확인한다.

이번에는 환경을 만들고 동작을 확인하는 데까지 진행했다. 실제 업무 코드에서 어느 정도까지 맡길 수 있는지는 더 써 봐야 알 것 같다.
