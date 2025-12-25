# GitHub Pages 배포 가이드

## 📋 GitHub Pages란?
GitHub에서 제공하는 무료 정적 웹사이트 호스팅 서비스입니다. 저장소에 파일을 올리면 자동으로 웹사이트로 배포됩니다.

---

## 🚀 단계별 사용 방법

### 1단계: GitHub 계정 생성
1. **https://github.com** 접속
2. "Sign up" 클릭하여 계정 생성
3. 이메일 인증 완료

### 2단계: 새 저장소(Repository) 생성
1. GitHub 로그인 후 우측 상단 **"+"** 버튼 클릭
2. **"New repository"** 선택
3. 저장소 설정:
   - **Repository name**: `my-resume` (원하는 이름)
   - **Description**: "자기소개서" (선택사항)
   - **Public** 선택 (Private는 유료)
   - **"Add a README file"** 체크 해제
   - **"Create repository"** 클릭

### 3단계: 파일 업로드
#### 방법 A: 웹에서 직접 업로드 (가장 간단)
1. 생성된 저장소 페이지에서 **"uploading an existing file"** 클릭
2. 또는 **"Add file" > "Upload files"** 클릭
3. `자기소개서` 폴더의 모든 파일 선택:
   - 자기소개서.html
   - 자기소개서.css
   - 자기소개서.js
4. 파일을 드래그 앤 드롭하거나 "choose your files" 클릭
5. 하단에 **"Commit changes"** 메시지 입력 (예: "첫 배포")
6. **"Commit changes"** 버튼 클릭

#### 방법 B: Git 명령어 사용 (고급)
```bash
cd 자기소개서
git init
git add .
git commit -m "첫 배포"
git branch -M main
git remote add origin https://github.com/[사용자명]/[저장소명].git
git push -u origin main
```

### 4단계: GitHub Pages 활성화
1. 저장소 페이지에서 **"Settings"** 탭 클릭
2. 왼쪽 메뉴에서 **"Pages"** 클릭
3. **"Source"** 섹션에서:
   - **"Deploy from a branch"** 선택
   - **Branch**: `main` (또는 `master`)
   - **Folder**: `/ (root)` 선택
4. **"Save"** 클릭

### 5단계: 파일명 변경 (중요!)
GitHub Pages는 기본적으로 `index.html`을 찾습니다.
1. 저장소에서 **"자기소개서.html"** 파일 클릭
2. 우측 상단 **연필 아이콘(✏️)** 클릭하여 편집
3. 파일명을 `index.html`로 변경
4. **"Commit changes"** 클릭

또는 새 파일로 `index.html` 생성:
1. **"Add file" > "Create new file"** 클릭
2. 파일명: `index.html`
3. `자기소개서.html`의 내용을 복사해서 붙여넣기
4. CSS, JS 파일 경로 수정:
   ```html
   <!-- 변경 전 -->
   <link rel="stylesheet" href="자기소개서.css">
   <script src="자기소개서.js"></script>
   
   <!-- 변경 후 -->
   <link rel="stylesheet" href="자기소개서.css">
   <script src="자기소개서.js"></script>
   ```
5. **"Commit new file"** 클릭

### 6단계: 배포 확인
1. Settings > Pages로 돌아가기
2. 몇 분 후 **"Your site is live at"** 메시지 확인
3. URL 형식: `https://[사용자명].github.io/[저장소명]`
   - 예: `https://kimminsoo.github.io/my-resume`
4. URL 클릭하여 사이트 확인

---

## 📸 화면 구성

### 저장소 생성 화면
```
Repository name: [my-resume        ]
Description:     [자기소개서        ]
☐ Public  ○ Private
☐ Add a README file
☐ Add .gitignore
☐ Choose a license

[Create repository]
```

### Pages 설정 화면
```
Settings > Pages

Source
○ Deploy from a branch
  Branch: [main ▼]  Folder: [/ (root) ▼]
  [Save]

Your site is live at:
https://[사용자명].github.io/[저장소명]
```

---

## ✅ 체크리스트

배포 전 확인사항:
- [ ] GitHub 계정 생성 완료
- [ ] 새 저장소 생성 완료
- [ ] 모든 파일 업로드 완료
- [ ] `index.html` 파일명으로 변경 또는 생성
- [ ] CSS, JS 파일 경로 확인
- [ ] Settings > Pages에서 배포 설정 완료
- [ ] 배포 완료 후 URL 확인

---

## 🎯 배포 후 할 일

1. **URL 확인**: Settings > Pages에서 URL 확인
2. **공유**: URL을 복사해서 공유
3. **업데이트**: 파일 수정 후 다시 업로드하면 자동 반영

---

## 💡 팁

- **커스텀 도메인**: Settings > Pages에서 커스텀 도메인 추가 가능
- **자동 배포**: 파일 업로드 시 자동으로 재배포됨
- **버전 관리**: Git으로 모든 변경 이력 관리 가능
- **무료**: Public 저장소는 완전 무료
- **HTTPS**: 자동으로 HTTPS 지원

---

## ⚠️ 주의사항

- **파일명 중요**: 반드시 `index.html`이어야 함
- **Public 저장소**: 무료 사용 시 저장소가 공개됨
- **배포 시간**: 처음 배포 시 1-2분 소요
- **업데이트**: 파일 수정 후 약 1분 후 반영

---

## 🔄 업데이트 방법

1. 저장소에서 파일 클릭
2. 연필 아이콘(✏️)으로 편집
3. 내용 수정
4. "Commit changes" 클릭
5. 1-2분 후 자동 반영

---

## 📞 문제 해결

**Q: Pages가 활성화되지 않아요**
- A: 저장소가 Public인지 확인하세요
- A: `index.html` 파일이 있는지 확인하세요

**Q: 페이지가 404 에러가 나와요**
- A: 파일명이 `index.html`인지 확인하세요
- A: 배포 완료까지 몇 분 기다려보세요

**Q: CSS/JS가 적용되지 않아요**
- A: 파일 경로가 상대 경로인지 확인하세요
- A: 파일명이 정확한지 확인하세요

**Q: URL을 변경하고 싶어요**
- A: 저장소 이름을 변경하면 URL도 변경됩니다
- A: Settings > General > Repository name 변경

---

## 🎨 추가 기능

### 커스텀 404 페이지
- `404.html` 파일을 추가하면 커스텀 에러 페이지 사용 가능

### 테마 선택
- Settings > Pages에서 Jekyll 테마 선택 가능 (선택사항)

### Actions로 자동 배포
- GitHub Actions를 사용하면 더 고급 배포 설정 가능

