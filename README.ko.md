# 2026 로컬 LLM GPU 서버 자동 계산기

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

설치·회원가입 없이 브라우저에서 바로 실행하는 로컬 AI GPU 서버 하드웨어 계산기입니다.
- **VRAM 천장 & OOM 판정**: 모델 가중치 + KV 캐시(FP16/INT8/INT4) + OS 오버헤드 + 동시 접속자 수 반영(GPU/Mac Studio 12종).
- **메모리 대역폭 예상 속도(	ok/s)**: 단일 요청 디코드 물리 상한 및 체감 속도 비교.
- **2026 한전 누진세 & WOL 절전 계산**: 주택용 저압 누진제(1,000kWh 슈퍼유저 포함)·일반용(갑)·WOL 자동 절전 월/연간 요금 산출.
- **3년 TCO & 클라우드 손익분기**: 탭 2 전기요금 원클릭 연동 + 36개월 누적 SVG 차트.
- **5초 중고·클라우드 GPU 검수 명령어**: 복사 버튼 포함.

라이브 주소: https://wjsghk7664.github.io/gpu-roofline-calc/