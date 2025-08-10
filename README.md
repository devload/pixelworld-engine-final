# 🎮 PixelWorld Engine

> **WebGL 기반 픽셀 아트 게임 렌더링 엔진**  
> TypeScript + Vite로 구축된 고성능 2D 게임 엔진

[![FPS](https://img.shields.io/badge/FPS-120+-brightgreen.svg)](https://github.com/devload/pixelworld-engine-final)
[![WebGL](https://img.shields.io/badge/WebGL-2.0-blue.svg)](https://github.com/devload/pixelworld-engine-final)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue.svg)](https://github.com/devload/pixelworld-engine-final)

![PixelWorld Engine Demo](screenshot.png)

## ✨ 주요 기능

### 🚀 **고성능 렌더링**
- **120+ FPS** 안정적 성능
- **WebGL 2.0** 하드웨어 가속
- **픽셀 퍼펙트** 렌더링
- **스프라이트 배치** 최적화 (최대 10,000개)

### 🎮 **게임 기능**
- **캐릭터 시스템**: 16x16 픽셀 캐릭터 + 걸음 애니메이션
- **타일맵 시스템**: 100x75 타일 월드 (1600x1200px)
- **카메라 시스템**: 부드러운 추적, 줌, 경계 제한
- **입력 시스템**: WASD + 방향키, 마우스 클릭 텔레포트

### 🗺️ **월드 생성**
- **절차 생성** 타일맵 (잔디, 물, 모래, 돌, 꽃)
- **장식 오브젝트** (나무, 바위)
- **7500+ 타일** 실시간 렌더링

## 🎯 데모

### 🕹️ **플레이 방법**
- **이동**: `WASD` 또는 `방향키 ↑↓←→`
- **텔레포트**: `마우스 클릭`
- **줌**: `마우스 휠`

### 📊 **실시간 정보**
- **FPS**: 114 (평균 120+)
- **카메라 위치**: (925, 588)
- **줌 레벨**: 2.00배
- **오브젝트 수**: 7571개

## 🚀 빠른 시작

```bash
# 저장소 클론
git clone https://github.com/devload/pixelworld-engine-final.git
cd pixelworld-engine-final

# 의존성 설치
npm install

# 개발 서버 실행
npm run dev
```

### 🌐 **데모 접속**
- **픽셀 아트 데모**: http://localhost:3000/pixel-demo.html
- **기본 데모**: http://localhost:3000/

## 💻 기술 스택

- **언어**: TypeScript 5.0
- **렌더링**: WebGL 2.0
- **빌드 도구**: Vite 4.0
- **수학 라이브러리**: gl-matrix

## 📈 성능

### 🎯 **최적화된 기능들**
- **Frustum Culling**: 화면에 보이는 타일만 렌더링
- **Sprite Batching**: 한 번의 드로우 콜로 수천 개 스프라이트
- **Pixel Perfect Camera**: 정수 좌표로 완벽한 픽셀 정렬
- **WebGL Buffer Optimization**: GPU 메모리 효율적 사용

### 📊 **벤치마크**
- **평균 FPS**: 120+
- **최대 스프라이트**: 10,000개
- **메모리 사용**: ~50MB

## 🔧 개발 과정

이 프로젝트는 **QA-개발 루프** 자동화 시스템으로 개발되었습니다:

### 🤖 **자동화 시스템**
1. **QA 에이전트**: Puppeteer로 브라우저 테스트
2. **개발 에이전트**: 코드 분석 및 수정
3. **분석 에이전트**: 문제 원인 파악
4. **리포트 에이전트**: 결과 문서화

### ✅ **해결된 주요 문제들**
- ✅ 렌더링 파이프라인 최적화
- ✅ 캐릭터 위치 및 카메라 추적 시스템
- ✅ 깜빡거림 현상 완전 제거
- ✅ 방향키 + WASD 통합 입력 시스템
- ✅ 픽셀 퍼펙트 렌더링 구현

## 🎮 Gather Town 스타일 개발 로드맵

이 엔진은 **Gather Town** 스타일의 소셜 게임 개발을 위한 기초로 설계되었습니다:

### 🔮 **계획된 기능들**
- 🌐 **멀티플레이어**: WebSocket 기반 실시간 동기화
- 💬 **채팅 시스템**: 말풍선 및 텍스트 채팅
- 🏠 **인터랙티브 오브젝트**: 건물, 가구, NPC
- 🎵 **사운드 시스템**: 배경음악 및 효과음
- 👥 **아바타 커스터마이징**: 다양한 캐릭터 스프라이트
- 🗺️ **맵 에디터**: 실시간 월드 편집 도구

## 📞 연락처

프로젝트 링크: [https://github.com/devload/pixelworld-engine-final](https://github.com/devload/pixelworld-engine-final)

---

<div align="center">

**🚀 PixelWorld Engine으로 픽셀 아트 게임을 만들어보세요!**

[Demo](http://localhost:3000/pixel-demo.html) • [Issues](https://github.com/devload/pixelworld-engine-final/issues)

</div>