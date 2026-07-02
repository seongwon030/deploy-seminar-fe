# Vercel 배포 가이드 (Fork 버전)

## 1. 사전 준비

- GitHub 계정 (https://github.com)
- Vercel 계정 (https://vercel.com) - GitHub로 가입 권장
- Node.js 설치 (https://nodejs.org)

---

## 2. 레포지토리 Fork 하기

### 2-1. GitHub에서 Fork
1. 원본 레포지토리 접속: `https://github.com/[세미나레포주소]/deploy-seminar-fe`
2. 우측 상단 **Fork** 버튼 클릭
3. **Create fork** 클릭
4. 본인 계정에 레포지토리가 복사됩니다

### 2-2. Fork한 레포지토리 클론
터미널(또는 Git Bash)을 열고 원하는 폴더로 이동 후:

```bash
git clone https://github.com/[본인아이디]/deploy-seminar-fe.git
cd deploy-seminar-fe
```

### 2-3. 로컬에서 테스트 (선택)
```bash
npm install
npm run dev
```
브라우저에서 `http://localhost:5173` 접속하여 앱 확인

---

## 3. Vercel에서 배포하기

### 3-1. Vercel 접속 및 로그인
1. https://vercel.com 접속
2. **Continue with GitHub** 클릭하여 로그인

### 3-2. 프로젝트 가져오기
1. 대시보드에서 **Add New...** → **Project** 클릭
2. **Import Git Repository** 에서 Fork한 레포지토리 찾기
3. **Import** 클릭

### 3-3. 프로젝트 설정 확인
Import 후 나오는 설정 화면에서 다음을 확인하세요:

| 항목 | 값 | 설명 |
|------|-----|------|
| **Project Name** | `deploy-seminar-fe` | 원하는 이름으로 변경 가능 |
| **Framework Preset** | `Vite` | 자동 감지됨 (변경 불필요) |
| **Root Directory** | `./` | 기본값 유지 |

**Build and Output Settings** (기본값 유지 - 수정 불필요):
- Build Command: `npm run build` 또는 `vite build`
- Output Directory: `dist`
- Install Command: `npm install`

### 3-4. 환경 변수 설정 (중요!)
1. **Environment Variables** 섹션 클릭하여 펼치기
2. 아래 내용 입력:
   - **Name**: `VITE_API_URL`
   - **Value**: `https://test-server-agaf.onrender.com`
3. **Add** 버튼 클릭

### 3-5. 배포 실행
1. **Deploy** 버튼 클릭
2. 배포 완료까지 1-2분 대기
3. 완료 후 제공되는 URL로 접속하여 확인!

---

## 4. 배포 확인

배포가 완료되면 `https://[프로젝트명].vercel.app` 형태의 URL이 생성됩니다.
해당 URL로 접속하여 Todo 앱이 정상 작동하는지 확인하세요.

---

## 5. 자주 발생하는 문제

### API 연결이 안 돼요 / Todo 목록이 안 불러와져요

**증상**: 브라우저 개발자 도구(F12) → Network 탭에서 `todos` 요청이 실패하고, 요청 URL이 `http://localhost:8080/api/todos`로 되어 있음

**원인**: `VITE_API_URL` 환경 변수가 설정되지 않아 기본값인 localhost로 요청이 감

**해결 방법**:
1. Vercel 대시보드 → Settings → Environment Variables 이동
2. `VITE_API_URL` 값이 `https://test-server-agaf.onrender.com`으로 설정되어 있는지 확인
3. 환경 변수 추가/수정 후 **반드시 Redeploy** 필요!
   - Deployments 탭 → 최신 배포의 ... 메뉴 → **Redeploy** 클릭

### 빌드 실패
- `npm run build` 명령어가 로컬에서 잘 작동하는지 먼저 확인
- 에러 메시지를 읽고 문제되는 코드 수정 후 다시 Push

### 코드 수정 후 반영이 안 돼요
- GitHub에 Push하면 Vercel이 자동으로 다시 배포합니다
- Deployments 탭에서 배포 상태 확인 가능

### Fork한 레포지토리가 Vercel에서 안 보여요
- Vercel의 GitHub 연동 권한 확인 필요
- Import 화면에서 **Adjust GitHub App Permissions** 클릭하여 권한 추가

---

## 6. 유용한 팁

- **Preview 배포**: main 브랜치가 아닌 다른 브랜치에 Push하면 Preview URL이 생성됩니다
- **롤백**: 문제 발생 시 이전 배포 버전으로 쉽게 롤백 가능
- **도메인 연결**: Settings → Domains에서 커스텀 도메인 연결 가능
- **원본 업데이트 반영**: 원본 레포에 변경사항이 있으면 GitHub에서 **Sync fork** 버튼으로 동기화 가능

---

## 환경 변수 정리

| 변수명 | 설명 | 예시 값 |
|--------|------|---------|
| `VITE_API_URL` | 백엔드 API 서버 주소 | `https://test-server-agaf.onrender.com` |

---

## 전체 흐름 요약

```
1. GitHub에서 레포지토리 Fork
   ↓
2. Fork한 레포 클론
   ↓
3. 로컬 테스트 (npm install → npm run dev)
   ↓
4. Vercel에서 Import + 환경변수 설정
   ↓
5. Deploy 완료!
```
