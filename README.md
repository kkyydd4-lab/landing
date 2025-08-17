# 랜딩페이지 프로젝트

이 프로젝트는 GitHub Pages를 통해 배포되는 현대적인 랜딩페이지입니다.

## 🚀 기능

- **반응형 디자인**: 모든 디바이스에서 완벽하게 작동
- **모던 UI/UX**: 최신 디자인 트렌드 적용
- **SEO 최적화**: 검색엔진 최적화를 위한 메타태그 설정
- **인터랙티브**: 스크롤 애니메이션 및 사용자 상호작용
- **자동 배포**: GitHub Actions를 통한 자동 배포

## 📁 프로젝트 구조

```
landing-page/
├── index.html          # 메인 HTML 파일
├── css/
│   └── style.css       # 스타일시트
├── js/
│   └── script.js       # JavaScript 파일
├── assets/             # 이미지, 아이콘 등
├── .github/
│   └── workflows/
│       └── deploy.yml  # GitHub Actions 배포 설정
└── README.md          # 프로젝트 문서
```

## 🛠️ 설치 및 실행

### 로컬 개발 환경

1. 저장소 클론
```bash
git clone https://github.com/yourusername/landing-page.git
cd landing-page
```

2. 로컬 서버 실행 (Python 사용 예시)
```bash
# Python 3
python -m http.server 8000

# 또는 Python 2
python -m SimpleHTTPServer 8000
```

3. 브라우저에서 `http://localhost:8000` 접속

### GitHub Pages 배포

1. GitHub에서 새 저장소 생성
2. 로컬 저장소를 GitHub에 푸시
```bash
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/landing-page.git
git push -u origin main
```

3. GitHub 저장소의 Settings > Pages에서 Source를 "GitHub Actions"로 설정
4. 자동으로 배포가 시작됩니다

## 🎨 커스터마이징

### 색상 변경
`css/style.css` 파일의 `:root` 섹션에서 CSS 변수를 수정하여 색상을 변경할 수 있습니다:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #f59e0b;
    /* 기타 색상 변수들... */
}
```

### 콘텐츠 수정
`index.html` 파일에서 다음 섹션들을 수정할 수 있습니다:
- Hero 섹션의 제목과 설명
- About 섹션의 회사 정보
- Services 섹션의 서비스 목록
- Contact 섹션의 연락처 정보

### 폰트 변경
Google Fonts를 사용하고 있으며, `index.html`의 head 섹션에서 폰트를 변경할 수 있습니다.

## 📱 반응형 디자인

이 랜딩페이지는 다음 브레이크포인트를 사용합니다:
- Desktop: 1200px 이상
- Tablet: 768px - 1199px
- Mobile: 767px 이하

## 🔧 기술 스택

- **HTML5**: 시맨틱 마크업
- **CSS3**: Flexbox, Grid, CSS Variables
- **JavaScript (ES6+)**: 인터랙티브 기능
- **Font Awesome**: 아이콘
- **Google Fonts**: 타이포그래피

## 📈 성능 최적화

- CSS와 JavaScript 최적화
- 이미지 지연 로딩 (Lazy Loading)
- 디바운스된 스크롤 이벤트
- 압축된 리소스

## 🤝 기여하기

1. 프로젝트를 포크합니다
2. 새로운 브랜치를 생성합니다 (`git checkout -b feature/AmazingFeature`)
3. 변경사항을 커밋합니다 (`git commit -m 'Add some AmazingFeature'`)
4. 브랜치에 푸시합니다 (`git push origin feature/AmazingFeature`)
5. Pull Request를 생성합니다

## 📄 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다. 자세한 내용은 `LICENSE` 파일을 참조하세요.

## 🆘 지원

문제가 있거나 질문이 있으시면 GitHub Issues를 통해 문의해주세요.

---

**배포된 사이트**: [https://yourusername.github.io/landing-page](https://yourusername.github.io/landing-page)