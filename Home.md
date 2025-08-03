# 🔥 HOT6 Wiki

## 📚 프로젝트 소개: Hot B66ks 도서 검색&추천 서비스 
- **팀명**: HOT6  
- **기간**: 2025년 07월 18일(금) ~ 2025년 08월 04일(월)  
- **목표**: API를 활용한 도서 검색 및 추천 서비스를 제공하는 서비스 구현

## 🔰 팀원 소개
| 김민지 | 남도현 | 박철순 | 정윤서 | 
| ------ | ----- | ------ | ----- | 
| <img width="234" height="234" alt="Image" src="https://github.com/user-attachments/assets/48d8c0f5-3e7d-4137-8f48-55835fdac18c" /> | <img width="234" height="234" alt="Image" src="https://github.com/user-attachments/assets/4a5f274d-4636-4957-826d-54d66552a9e1" /> | <img width="234" height="234" alt="Image" src="https://github.com/user-attachments/assets/c8ba88bc-f55c-4e52-a3c2-070a1c5c0381" /> | <img width="234" height="234" alt="Image" src="https://github.com/user-attachments/assets/9600a4f8-d752-4cc9-875a-ad0c76c48882" /> |
| <div align="center">ESFJ</div> | <div align="center">INFP</div> | <div align="center">ISTP</div> | <div align="center">ENTJ<div> | 
| <div align="center">개발자</div> | <div align="center">개발자</div> | <div align="center">개발자</div> | <div align="center">개발자</div> | 

## 🎯 프로젝트 목표
- **API** 를 활용한 검색 기능 구현
- **로컬 스토리지** 를 활용해 데이터 불러오기 기능 구현
- **모달** 다이얼로그를 활용한 도서 상세내용 기능 구현

## 🛠 기술 스택
| 분류         | 기술 스택                 |
| ------------ | --------------------------|
| 언어         |  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/> <img src="https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css3&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> |
| OS          | <img src="https://img.shields.io/badge/Windows-1572B6?style=flat-square&logo=windows&logoColor=white"/> <img src="https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white"/> |
| 개발환경     | <img src="https://img.shields.io/badge/Visual Studio Code-00B2E3?style=flat-square&logo=vscode&logoColor=white"/> <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/> |
| 디자인       | <img src="https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white"/> |
| 버전관리     | <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=GitHub&logoColor=white"/> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/> |
| 커뮤니케이션 | <img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white"/> <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white"/> |
| API        | <img src="https://img.shields.io/badge/NAVER-03C75A?style=flat-square&logo=naver&logoColor=white"/> |
| 배포        | <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=Vercel&logoColor=white"/> |

## 📁 폴더 구조
<details> 
<summary>폴더 구조 보기</summary>
  
```
🔥 **HOT6**
├── 📁 .github
├── 📁 .vercel
├── 📁 .vscode
├── 📁 .api
│   └── search.js
├── 📁 dist
│   ├── 📁 assets
│   ├── 📁 favicon
│   ├── 📁 logos
│   ├── 📁 src
│   └── index.html
├── 📁 node_modules
├── 🌐 public
│   ├── 📁 favicon
│   └── 📁 logos
├── 📁 src
│   ├── 📁 assets
│   │   ├── 📁 images
│   │   │   ├── 📁 about
│   │   │   ├── 📁 author
│   │   │   ├── 📁 bg
│   │   │   ├── 📁 icons
│   │   │   ├── 📁 landing
│   │   │   └── 📁 others
│   │   └── 📁 styles
│   │   │   ├── 📁 common
│   │   │   │   ├── a11y.css
│   │   │   │   ├── animation.css
│   │   │   │   ├── base.css
│   │   │   │   ├── modern-reset.css
│   │   │   │   ├── normalize.css
│   │   │   │   └── theme.css
│   ├── 📁 components
│   │   ├── 📁 book-modal
│   │   ├── 📁 button
│   │   ├── 📁 card
│   │   ├── 📁 footer
│   │   ├── 📁 go-to-top
│   │   ├── 📁 header
│   │   ├── 📁 navigation-bar
│   │   ├── 📁 profile-card
│   │   └── 📁 searchbar
│   ├── 📁 modules
│   │   ├── dompurify.js
│   │   └── gsap.js
│   ├── 📁 pages
│   │   ├── 📁 about
│   │   ├── 📁 author
│   │   ├── 📁 favorites
│   │   ├── 📁 home
│   │   ├── 📁 landing
│   │   └── 📁 main-page
│   ├── 📁 scripts
│   │   ├── author.js
│   │   ├── clear-button.js
│   │   ├── go-to-top.js
│   │   ├── home.js
│   │   ├── main-page.js
│   │   ├── move-search-bar.js
│   │   ├── navigation-favorite-count.js
│   │   ├── redirection.js
│   │   └── render-favorite.js
│   ├── 📁 utils
│   │   ├── add-color-to-card-fav.js
│   │   ├── add-color-to-modal-fav.js
│   │   ├── create-card.js
│   │   ├── get-favorite-book-from-card.js
│   │   ├── get-favorite-book-from-modal.js
│   │   ├── is-overflow.js
│   │   ├── modal.js
│   │   ├── search-book.js
│   ├── main.js
│   ├── main.css
├── .editorconfig
├── .env
├── .gitattributes
├── .gitignore
├── .npmrc
├── .prettierrc.cjs
├── eslint.config.mjs
├── index.html
├── package.json
├── pnpm-lock.yami
├── pnpm-workspace.yami
├── README.md   
└── vite.config.js                 
```
</details>

## 🔗 주요 링크
- **배포사이트**: [배포 사이트](https://hot-6.vercel.app/)
- **GitHub Repository**: [깃허브 레포](https://github.com/FRONTENDBOOTCAMP-14th/HOT6)
- **Notion 문서**: [팀 노션 페이지](https://www.notion.so/23273873401a805eab47ff72db69b5b7?source=copy_link)
- **피그마 시안**: [Hotbooks 시안](https://www.figma.com/design/jCqf0j00AX1X4N84sP6PU1/Untitled?node-id=50-197&p=f&t=lZu4z89W1ijjb74F-0)

## 📋 Wiki 페이지 목록
- **[Home](Home)** - 프로젝트 개요 (현재 페이지)
- **[스프린트](스프린트)** - 주차별 목표 및 진행 계획
- **[컨벤션](컨벤션)** - 코딩 컨벤션 및 개발 규칙
- **[폴더 구조](폴더-구조)** - 프로젝트 폴더 구조
- **[회고](회고)** - 프로젝트 회고
- **[회의](회의)** - 회의록 및 논의사항 기록