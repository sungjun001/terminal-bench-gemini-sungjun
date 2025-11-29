# terminal-bench-gemini-sungjun

Google Gemini AI를 사용하는 명령줄 도구(CLI) 실행 환경입니다.

## 기능

- 💬 대화형 채팅 모드
- 📝 단일 프롬프트 실행
- 📋 사용 가능한 모델 목록 확인
- ✅ API 연결 테스트

## 요구사항

- Python 3.13 이상

## 설치 방법

### 1. Python 가상 환경 생성 및 활성화

Python 3.13이 설치되어 있는지 확인:
```bash
python3.13 --version
```

가상 환경 생성:
```bash
python3.13 -m venv venv
source venv/bin/activate  # Linux/Mac
# 또는
venv\Scripts\activate  # Windows
```

**참고**: pyenv를 사용하는 경우 `.python-version` 파일이 자동으로 Python 3.13을 사용하도록 설정됩니다.

### 2. 의존성 설치

```bash
pip install -r requirements.txt
```

### 3. API 키 설정

Google Gemini API 키를 발급받아야 합니다:
- [Google AI Studio](https://makersuite.google.com/app/apikey)에서 API 키 발급

환경 변수 설정 방법:

**방법 1: .env 파일 생성**
```bash
cp env.example .env
# .env 파일을 편집하여 GEMINI_API_KEY를 설정하세요
```

**방법 2: 환경 변수 직접 설정**
```bash
export GEMINI_API_KEY=your_api_key_here
```

## 사용 방법

### 대화형 모드

```bash
python gemini_cli.py chat
```

또는

```bash
python gemini_cli.py chat --stream
```

### 단일 프롬프트 실행

```bash
python gemini_cli.py chat "파이썬으로 Hello World를 출력하는 코드를 작성해주세요"
```

### 옵션 사용

```bash
# 온도 조절 (0.0-1.0)
python gemini_cli.py chat "질문" --temperature 0.5

# 최대 토큰 수 제한
python gemini_cli.py chat "질문" --max-tokens 500

# 다른 모델 사용
python gemini_cli.py chat "질문" --model gemini-pro
```

### 사용 가능한 모델 목록 보기

```bash
python gemini_cli.py models
```

### API 연결 테스트

```bash
python gemini_cli.py test
```

## 도움말

```bash
python gemini_cli.py --help
python gemini_cli.py chat --help
```

## 실행 가능하게 만들기 (선택사항)

```bash
chmod +x gemini_cli.py
```

그러면 다음과 같이 실행할 수 있습니다:

```bash
./gemini_cli.py chat
```
