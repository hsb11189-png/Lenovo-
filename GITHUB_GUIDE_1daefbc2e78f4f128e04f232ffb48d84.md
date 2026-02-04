# 📁 GitHub Repository 파일 구조

## 🚀 **즉시 사용 가능한 소스코드**

이 프로젝트는 **완전히 작동하는 Lenovo 기술정보 검색 대시보드**입니다.

### 📋 **주요 특징**
- ✅ **실시간 검색**: 제목, 모델명, PDF 내용까지 통합 검색
- ✅ **우선순위 시스템**: QI/HT(빨간색), KM(노란색), Sharing(파란색)
- ✅ **파일 다운로드**: 기술서, PDF, TGS 매뉴얼 링크
- ✅ **반응형 디자인**: 모바일/데스크톱 완벽 지원
- ✅ **실시간 데이터**: Supabase 백엔드 연동

---

## 📂 **핵심 파일 구조**

```
lenovo-tech-dashboard/
├── 📄 README.md                    # 프로젝트 설명서
├── 📄 package.json                 # 의존성 및 스크립트
├── 📄 tailwind.config.ts          # Tailwind CSS 설정
├── 📄 vite.config.ts              # Vite 빌드 설정
│
├── 📁 src/
│   ├── 📄 index.css               # 디자인 시스템 (우선순위 색상)
│   ├── 📄 App.tsx                 # 메인 앱 컴포넌트
│   │
│   ├── 📁 pages/
│   │   └── 📄 Index.tsx           # 메인 대시보드 페이지
│   │
│   ├── 📁 components/
│   │   ├── 📄 TechInfoCard.tsx    # 기술정보 카드 컴포넌트
│   │   ├── 📄 SearchBar.tsx       # 검색 및 필터 컴포넌트
│   │   └── 📁 ui/                 # shadcn/ui 컴포넌트들
│   │
│   ├── 📁 types/
│   │   └── 📄 database.ts         # TypeScript 타입 정의
│   │
│   ├── 📁 services/
│   │   └── 📄 techInfoService.ts  # 데이터 서비스 로직
│   │
│   └── 📁 integrations/
│       └── 📁 supabase/
│           └── 📄 client.ts       # Supabase 클라이언트
│
├── 📁 supabase/
│   ├── 📁 migrations/             # 데이터베이스 스키마
│   └── 📁 edge_function/          # 서버리스 함수들
│
└── 📁 public/
    ├── 📄 *.csv                   # CSV 템플릿 파일들
    └── 📁 images/                 # 이미지 리소스
```

---

## 🛠️ **설치 및 실행**

### 1️⃣ **프로젝트 클론**
```bash
git clone https://github.com/your-username/lenovo-tech-dashboard.git
cd lenovo-tech-dashboard
```

### 2️⃣ **의존성 설치**
```bash
npm install
# 또는
pnpm install
```

### 3️⃣ **환경 변수 설정**
`.env.local` 파일 생성:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 4️⃣ **개발 서버 실행**
```bash
npm run dev
```

### 5️⃣ **빌드**
```bash
npm run build
```

---

## 🗄️ **데이터베이스 스키마**

### **tech_data 테이블**
```sql
CREATE TABLE public.tech_data (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  date_info DATE NOT NULL,
  grade TEXT NOT NULL CHECK (grade IN ('QI', 'HT', 'KM', 'Sharing', 'QI=HT')),
  model TEXT NOT NULL,
  description TEXT,
  product_group TEXT DEFAULT 'LBG',
  file_link TEXT,
  pdf_link TEXT,
  tgs_manual_link TEXT,
  pdf_content TEXT,
  tgs_manual_content TEXT
);
```

---

## 📊 **CSV 데이터 형식**
```csv
title,date_info,grade,model,description,product_group,file_link,pdf_link,tgs_manual_link
"Chromebook Diagnostics v1.1.0","2026-01-15","QI","Chromebook 전체","ChromeBook의 Diagnostic tool 설명","LBG","https://drive.google.com/...","https://drive.google.com/...",""
```

---

## 🎨 **우선순위 색상 시스템**
- 🔴 **QI/HT (1순위)**: 빨간색 (`bg-red-50`, `border-red-500`)
- 🟡 **KM (2순위)**: 노란색 (`bg-yellow-50`, `border-yellow-500`)
- 🔵 **Sharing (3순위)**: 파란색 (`bg-blue-50`, `border-blue-500`)

---

## 🔧 **주요 기능**

### ✨ **검색 기능**
- 제목, 모델명, 파일명 통합 검색
- PDF 내용까지 검색 가능
- 실시간 필터링

### 🏷️ **태그 시스템**
- 등급별 색상 태그 (QI, HT, KM, Sharing)
- 제품군 분류 (공통, TBG, LBG)
- 우선순위 자동 정렬

### 📱 **반응형 디자인**
- 모바일 최적화
- 태블릿/데스크톱 지원
- 터치 친화적 UI

### 🔗 **파일 관리**
- 기술서 적용 파일 다운로드
- PDF 문서 링크
- TGS 매뉴얼 관리

---

## 🚀 **배포**
```bash
# 빌드
npm run build

# Surge.sh 배포
npx surge dist your-domain.surge.sh
```

---

## 📞 **지원**
- **개발팀**: TGS Account운영2팀
- **라이선스**: MIT License
- **기술 스택**: React + TypeScript + Supabase + Tailwind CSS

---

## 🎯 **즉시 사용 가능**
이 코드는 **완전히 작동하는 상태**입니다. 
Supabase 설정만 완료하면 바로 사용할 수 있습니다! 🚀