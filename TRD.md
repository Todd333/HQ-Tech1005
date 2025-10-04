# Technical Requirements Document (TRD)

## 기술 개요

### 프로젝트명
HQS Forum - Computerized System Validation Platform

### 기술 스택 요약
- **Frontend**: React 18 + TypeScript + Vite
- **UI Framework**: shadcn/ui + Radix UI + Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Auth + Real-time)
- **Routing**: React Router v6
- **State Management**: TanStack Query (React Query)
- **Form Management**: React Hook Form + Zod
- **Build Tool**: Vite with SWC

---

## 시스템 아키텍처

### 전체 구조
```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  React 18 + TypeScript + Tailwind CSS + shadcn/ui           │
└─────────────────────────┬───────────────────────────────────┘
                          │ HTTPS/REST
┌─────────────────────────▼───────────────────────────────────┐
│                    Supabase Platform                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Auth        │  │  Database    │  │  Real-time   │      │
│  │  (GoTrue)    │  │  (PostgreSQL)│  │  (WebSocket) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                   External Services                          │
│  - Make.com (Email Webhook)                                 │
│  - Google OAuth                                             │
└─────────────────────────────────────────────────────────────┘
```

### 레이어 아키텍처

#### Presentation Layer
- **Pages**: Index, Board, Auth, Contact, NotFound
- **Components**: 재사용 가능한 UI 컴포넌트 (shadcn/ui)
- **Hooks**: 커스텀 React 훅 (use-toast, use-mobile)

#### Business Logic Layer
- **TanStack Query**: 서버 상태 관리 및 캐싱
- **React Hook Form**: 폼 상태 및 검증
- **Zod**: 스키마 기반 데이터 검증

#### Data Layer
- **Supabase Client**: API 통신 및 인증
- **Database Functions**: PostgreSQL 저장 함수 (RPC)
- **Row Level Security**: 데이터베이스 레벨 보안

---

## 데이터베이스 스키마

### 주요 테이블

#### 1. posts (게시글)
```sql
CREATE TABLE public.posts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id UUID REFERENCES posts(id) ON DELETE CASCADE,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title VARCHAR(500),
  content TEXT NOT NULL,
  author_name VARCHAR(100) NOT NULL,
  author_password_hash TEXT,
  security_key_id UUID REFERENCES security_keys(id),
  depth INTEGER DEFAULT 0,
  sort_order INTEGER DEFAULT 0,
  view_count INTEGER DEFAULT 0,
  is_deleted BOOLEAN DEFAULT false,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Indexes
CREATE INDEX idx_posts_parent_id ON posts(parent_id);
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_is_deleted ON posts(is_deleted);
```

#### 2. profiles (사용자 프로필)
```sql
CREATE TABLE public.profiles (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID UNIQUE NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  display_name TEXT,
  avatar_url TEXT,
  email TEXT,
  role TEXT DEFAULT 'User',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Indexes
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
```

#### 3. security_keys (보안키)
```sql
CREATE TABLE public.security_keys (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key_name VARCHAR(100) NOT NULL UNIQUE,
  key_hash TEXT NOT NULL,
  description TEXT,
  is_active BOOLEAN DEFAULT true,
  expires_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

#### 4. security_key_requests (보안키 요청)
```sql
CREATE TABLE public.security_key_requests (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  full_name VARCHAR(200) NOT NULL,
  email VARCHAR(255) NOT NULL,
  organization VARCHAR(200),
  purpose TEXT NOT NULL,
  status VARCHAR(50) DEFAULT 'pending',
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

#### 5. contacts (문의)
```sql
CREATE TABLE public.contacts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL,
  company VARCHAR(200) NOT NULL,
  job_title VARCHAR(200),
  country VARCHAR(100),
  contact_role VARCHAR(100),
  message TEXT NOT NULL,
  user_agent TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Index
CREATE INDEX idx_contacts_created_at ON contacts(created_at DESC);
```

#### 6. banned_ips (IP 차단)
```sql
CREATE TABLE public.banned_ips (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  ip_address INET NOT NULL UNIQUE,
  reason TEXT,
  expires_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);

-- Index
CREATE INDEX idx_banned_ips_ip_address ON banned_ips(ip_address);
```

#### 7. post_stats (게시글 통계)
```sql
CREATE TABLE public.post_stats (
  post_id UUID PRIMARY KEY REFERENCES posts(id) ON DELETE CASCADE,
  view_count INTEGER DEFAULT 0,
  like_count INTEGER DEFAULT 0,
  reply_count INTEGER DEFAULT 0,
  last_reply_at TIMESTAMP WITH TIME ZONE,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

#### 8. post_reports (신고)
```sql
CREATE TABLE public.post_reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  reporter_ip INET,
  reason TEXT NOT NULL,
  status VARCHAR(50) DEFAULT 'pending',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

#### 9. board_settings (게시판 설정)
```sql
CREATE TABLE public.board_settings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key VARCHAR(100) NOT NULL UNIQUE,
  value TEXT,
  description TEXT,
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

---

## 데이터베이스 함수 (RPC)

### 1. create_post
게시글 생성 (인증 및 익명 사용자 모두 지원)

```sql
CREATE FUNCTION public.create_post(
  p_parent_id UUID DEFAULT NULL,
  p_title VARCHAR DEFAULT NULL,
  p_content TEXT DEFAULT '',
  p_author_name VARCHAR DEFAULT '',
  p_author_password TEXT DEFAULT '',
  p_security_key TEXT DEFAULT '',
  p_ip_address INET DEFAULT NULL,
  p_user_agent TEXT DEFAULT NULL
) RETURNS UUID
```

**기능**:
- 입력값 검증 (내용, 작성자명, 비밀번호)
- 인증 사용자 확인 (auth.uid())
- 익명 사용자: IP 차단 확인 + 보안키 검증
- 부모 게시글 존재 확인
- 최대 깊이 제한 (10단계)
- bcrypt 비밀번호 해싱
- 게시글 삽입 후 ID 반환

### 2. get_thread_posts_safe
스레드 게시글 안전 조회

```sql
CREATE FUNCTION public.get_thread_posts_safe(
  p_parent_id UUID DEFAULT NULL,
  p_limit INTEGER DEFAULT 50,
  p_offset INTEGER DEFAULT 0
) RETURNS TABLE(...)
```

**기능**:
- 재귀 CTE로 스레드 구조 조회
- 삭제되지 않은 게시글만 반환
- 통계 정보 포함 (조회수, 댓글수, 좋아요)
- 정렬: 최상위는 최신순, 답글은 순서대로

### 3. delete_post_admin
게시글 삭제 (관리자 및 작성자)

```sql
CREATE FUNCTION public.delete_post_admin(
  p_post_id UUID,
  p_author_password TEXT DEFAULT NULL,
  p_admin_user_id UUID DEFAULT NULL
) RETURNS BOOLEAN
```

**기능**:
- 관리자 권한 확인 (profiles.role = 'Admin')
- 일반 사용자: 비밀번호 검증
- 소프트 삭제 (is_deleted = true)

### 4. verify_security_key
보안키 검증

```sql
CREATE FUNCTION public.verify_security_key(
  key_input TEXT
) RETURNS UUID
```

**기능**:
- 활성화된 보안키 조회
- 만료되지 않은 보안키만
- bcrypt 해시 비교
- 일치 시 보안키 ID 반환

### 5. is_ip_banned
IP 차단 확인

```sql
CREATE FUNCTION public.is_ip_banned(
  ip_addr INET
) RETURNS BOOLEAN
```

**기능**:
- 차단 목록에서 IP 조회
- 만료일 확인
- 차단 여부 반환

### 6. increment_view_count
조회수 증가

```sql
CREATE FUNCTION public.increment_view_count(
  post_id_param UUID
) RETURNS VOID
```

**기능**:
- post_stats 테이블 UPSERT
- view_count 1 증가
- 동시성 제어 (ON CONFLICT)

---

## Row Level Security (RLS) 정책

### posts 테이블
```sql
-- 직접 접근 차단 (함수를 통해서만)
CREATE POLICY "posts_no_direct_access"
ON public.posts FOR ALL USING (false);

-- 읽기: 삭제되지 않은 게시글만
CREATE POLICY "Posts are publicly readable"
ON public.posts FOR SELECT USING (NOT is_deleted);

-- 쓰기: 인증된 사용자만
CREATE POLICY "Authenticated users can create posts"
ON public.posts FOR INSERT
WITH CHECK (auth.uid() = user_id OR user_id IS NULL);
```

### profiles 테이블
```sql
-- 모두 조회 가능
CREATE POLICY "Profiles are viewable by everyone"
ON public.profiles FOR SELECT USING (true);

-- 본인만 수정 가능
CREATE POLICY "Users can update their own profile"
ON public.profiles FOR UPDATE
USING (auth.uid() = user_id);

-- 본인만 삽입 가능
CREATE POLICY "Users can insert their own profile"
ON public.profiles FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

### security_keys 테이블
```sql
-- 완전 비공개
CREATE POLICY "security_keys_no_access"
ON public.security_keys FOR ALL USING (false);
```

### contacts 테이블
```sql
-- 누구나 삽입 가능
CREATE POLICY "Anyone can insert contacts"
ON public.contacts FOR INSERT WITH CHECK (true);

-- 조회는 인증된 사용자만
CREATE POLICY "Authenticated users can view contacts"
ON public.contacts FOR SELECT
USING (auth.role() = 'authenticated');
```

---

## 인증 및 권한

### Supabase Auth 설정

#### Google OAuth
```typescript
await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth`
  }
});
```

#### Email/Password
```typescript
// 회원가입
await supabase.auth.signUp({
  email,
  password,
  options: {
    emailRedirectTo: `${window.location.origin}/`
  }
});

// 로그인
await supabase.auth.signInWithPassword({
  email,
  password
});
```

### 프로필 자동 생성
```sql
CREATE FUNCTION public.handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO public.profiles (user_id, display_name, email)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data ->> 'full_name',
             NEW.raw_user_meta_data ->> 'name'),
    NEW.email
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION public.handle_new_user();
```

### 역할 기반 접근 제어 (RBAC)

#### 역할 정의
- **User**: 일반 사용자 (기본값)
- **Admin**: 관리자 (모든 권한)

#### 권한 매트릭스
| 기능 | User | Admin |
|------|------|-------|
| 게시글 조회 | ✅ | ✅ |
| 게시글 작성 | ✅ | ✅ |
| 본인 게시글 삭제 | ✅ | ✅ |
| 타인 게시글 삭제 | ❌ | ✅ |
| 댓글 작성 | ✅ | ✅ |
| 프로필 수정 | ✅ (본인만) | ✅ |
| 보안키 관리 | ❌ | ✅ |
| IP 차단 관리 | ❌ | ✅ |

---

## 프론트엔드 아키텍처

### 디렉토리 구조
```
threadsafe-write/src/
├── App.tsx                 # 앱 엔트리포인트
├── main.tsx               # Vite 엔트리포인트
├── pages/                 # 페이지 컴포넌트
│   ├── Index.tsx         # 랜딩 페이지
│   ├── Board.tsx         # 게시판
│   ├── Auth.tsx          # 인증 페이지
│   ├── Contact.tsx       # 문의 양식
│   └── NotFound.tsx      # 404 페이지
├── components/
│   └── ui/               # shadcn/ui 컴포넌트
│       ├── button.tsx
│       ├── card.tsx
│       ├── input.tsx
│       ├── dialog.tsx
│       └── ...
├── hooks/                # 커스텀 훅
│   ├── use-toast.ts
│   └── use-mobile.tsx
├── integrations/
│   └── supabase/         # Supabase 통합
│       ├── client.ts     # Supabase 클라이언트
│       └── types.ts      # 타입 정의
└── lib/
    └── utils.ts          # 유틸리티 함수
```

### 라우팅 구조
```typescript
<BrowserRouter>
  <Routes>
    <Route path="/" element={<Index />} />
    <Route path="/board" element={<Board />} />
    <Route path="/auth" element={<Auth />} />
    <Route path="/contact" element={<Contact />} />
    <Route path="*" element={<NotFound />} />
  </Routes>
</BrowserRouter>
```

### 상태 관리

#### Auth State (Supabase)
```typescript
const [user, setUser] = useState<User | null>(null);
const [session, setSession] = useState<Session | null>(null);

useEffect(() => {
  const { data: { subscription } } = supabase.auth.onAuthStateChange(
    (event, session) => {
      setSession(session);
      setUser(session?.user ?? null);
    }
  );

  return () => subscription.unsubscribe();
}, []);
```

#### Server State (TanStack Query)
```typescript
const queryClient = new QueryClient();

<QueryClientProvider client={queryClient}>
  {/* App */}
</QueryClientProvider>
```

#### Form State (React Hook Form)
```typescript
const form = useForm<FormData>({
  resolver: zodResolver(schema),
  defaultValues: {
    firstName: '',
    email: '',
    // ...
  }
});
```

---

## API 인터페이스

### Supabase RPC 호출

#### 게시글 조회
```typescript
const { data, error } = await supabase.rpc("get_thread_posts_safe", {
  p_parent_id: parentId,
  p_limit: 50,
  p_offset: 0
});
```

#### 게시글 작성
```typescript
const { data, error } = await supabase.rpc("create_post", {
  p_parent_id: replyToPost || parentId,
  p_title: title || null,
  p_content: content,
  p_author_name: authorName,
  p_author_password: password,
  p_security_key: securityKey,
  p_ip_address: null,
  p_user_agent: navigator.userAgent
});
```

#### 게시글 삭제
```typescript
const { data, error } = await supabase.rpc("delete_post_admin", {
  p_post_id: deletePostId,
  p_author_password: isAdmin ? null : deletePassword,
  p_admin_user_id: isAdmin ? user?.id : null
});
```

#### 조회수 증가
```typescript
await supabase.rpc("increment_view_count", {
  post_id_param: postId
});
```

### Direct Table Operations

#### 프로필 조회
```typescript
const { data, error } = await supabase
  .from('profiles')
  .select('*')
  .eq('user_id', userId)
  .maybeSingle();
```

#### 문의 제출
```typescript
const { error } = await supabase
  .from('contacts')
  .insert({
    first_name: formData.firstName,
    last_name: formData.lastName,
    email: formData.email,
    company: formData.company,
    job_title: formData.jobTitle || null,
    country: formData.country || null,
    contact_role: formData.contactRole || null,
    message: formData.message,
    user_agent: navigator.userAgent
  });
```

---

## 외부 통합

### Make.com Webhook (이메일 알림)

**엔드포인트**:
```
https://hook.us2.make.com/34rk7u1kfz5axplpo7j5v1viuwgvzvkx
```

**페이로드**:
```typescript
await fetch(webhookUrl, {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    first_name: formData.firstName,
    last_name: formData.lastName,
    email: formData.email,
    company: formData.company,
    job_title: formData.jobTitle,
    country: formData.country,
    contact_role: formData.contactRole,
    message: formData.message
  })
});
```

---

## 보안 고려사항

### 1. 비밀번호 보안
- **해싱**: bcrypt 알고리즘 (gen_salt('bf'))
- **평문 저장 금지**: author_password_hash만 저장
- **최소 길이**: 4자 이상

### 2. SQL Injection 방지
- Parameterized Queries 사용
- Supabase RPC 함수 사용
- search_path 설정: `SET search_path TO 'public', 'extensions'`

### 3. XSS 방지
- React의 자동 이스케이프
- DOMPurify 사용 고려 (HTML 콘텐츠 시)
- CSP (Content Security Policy) 헤더

### 4. CSRF 방지
- Supabase JWT 토큰 검증
- SameSite 쿠키 설정

### 5. Rate Limiting
- Supabase 내장 Rate Limiting
- 게시글 작성: 1분당 5회
- API 호출: 초당 100회

### 6. HTTPS 강제
- 모든 트래픽 HTTPS
- HSTS 헤더 활성화

---

## 성능 최적화

### 1. 데이터베이스 최적화

#### 인덱스
```sql
-- Posts 테이블
CREATE INDEX idx_posts_parent_id ON posts(parent_id);
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_posts_created_at ON posts(created_at DESC);
CREATE INDEX idx_posts_is_deleted ON posts(is_deleted);

-- Profiles 테이블
CREATE INDEX idx_profiles_user_id ON profiles(user_id);

-- Contacts 테이블
CREATE INDEX idx_contacts_created_at ON contacts(created_at DESC);
```

#### 쿼리 최적화
- 재귀 CTE에 깊이 제한 (level < 20)
- LIMIT/OFFSET 페이지네이션
- 필요한 컬럼만 SELECT

### 2. 프론트엔드 최적화

#### 코드 스플리팅
```typescript
const Board = lazy(() => import('./pages/Board'));
```

#### 이미지 최적화
- WebP 포맷 사용
- Lazy Loading
- CDN 캐싱

#### 번들 최적화
- Vite 빌드 최적화
- Tree-shaking
- Minification

### 3. 캐싱 전략

#### React Query 캐싱
```typescript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5분
      cacheTime: 10 * 60 * 1000, // 10분
    },
  },
});
```

#### 브라우저 캐싱
- 정적 자산: 1년
- API 응답: no-cache (revalidate)

---

## 모니터링 및 로깅

### 에러 추적
- Console 로깅
- Sentry 통합 (향후)

### 성능 모니터링
- Web Vitals (LCP, FID, CLS)
- Lighthouse CI

### 데이터베이스 모니터링
- Supabase Dashboard
- Slow Query 분석

---

## 배포 및 DevOps

### 배포 환경
- **플랫폼**: Lovable.dev
- **자동 배포**: Git push 시 자동 배포
- **환경 변수**: .env 파일 (로컬), Lovable 설정 (프로덕션)

### 환경 변수
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
```

### 빌드 명령어
```bash
# 개발 서버
npm run dev

# 프로덕션 빌드
npm run build

# 개발 모드 빌드
npm run build:dev

# 미리보기
npm run preview

# Lint
npm run lint
```

---

## 테스팅 전략

### 단위 테스트 (향후)
- Jest + React Testing Library
- 컴포넌트 테스트
- 유틸리티 함수 테스트

### 통합 테스트 (향후)
- Cypress
- E2E 시나리오 테스트

### 데이터베이스 테스트
- pgTAP (PostgreSQL 테스팅)
- 함수 단위 테스트

---

## 마이그레이션 전략

### 데이터베이스 마이그레이션
- Supabase 마이그레이션 시스템 사용
- 순차적 마이그레이션 파일
- Rollback 전략

### 스키마 변경 프로세스
1. 로컬에서 마이그레이션 작성
2. 테스트 환경 적용
3. 프로덕션 적용
4. RLS 정책 업데이트

---

## 확장성 고려사항

### 수평 확장
- Supabase 클라우드 자동 확장
- Read Replica 활용

### 수직 확장
- 데이터베이스 인스턴스 업그레이드
- 메모리 증설

### 캐싱 계층 추가
- Redis (향후)
- CDN (정적 자산)

---

## 기술 부채 및 개선 사항

### 현재 알려진 이슈
1. 익명 게시 기능 비활성화 (보안키 시스템 재검토 필요)
2. 실시간 알림 부재
3. 게시글 검색 기능 부재
4. 파일 첨부 기능 부재

### 향후 개선 계획
1. **검색 엔진**: PostgreSQL Full-Text Search 또는 Algolia
2. **실시간 기능**: Supabase Real-time 활용
3. **파일 스토리지**: Supabase Storage 통합
4. **알림 시스템**: 이메일 + 인앱 알림

---

## 의존성 관리

### 주요 의존성
```json
{
  "react": "^18.3.1",
  "react-dom": "^18.3.1",
  "react-router-dom": "^6.30.1",
  "@supabase/supabase-js": "^2.56.0",
  "@tanstack/react-query": "^5.83.0",
  "react-hook-form": "^7.61.1",
  "zod": "^3.25.76",
  "tailwindcss": "^3.4.17"
}
```

### 업데이트 전략
- 주간 의존성 확인
- 보안 패치 즉시 적용
- Major 버전 업그레이드: 테스트 후 적용

---

## 문서 및 참고자료

### API 문서
- Supabase API: https://supabase.com/docs/reference/javascript
- React Router: https://reactrouter.com/
- TanStack Query: https://tanstack.com/query/

### 내부 문서
- [PRD.md](PRD.md): 제품 요구사항 문서
- [CLAUDE.md](threadsafe-write/CLAUDE.md): 프로젝트 가이드

### 코드 스타일
- ESLint 설정 준수
- Prettier (향후)
- TypeScript strict mode (부분적)

---

## 변경 이력

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|-----------|--------|
| 1.0 | 2025-01-XX | 초기 TRD 작성 | Claude Code |

---

## 부록

### A. 데이터베이스 ER 다이어그램
```
auth.users (Supabase Auth)
    │
    ├──< profiles (1:1)
    │       ├── user_id (FK)
    │       ├── display_name
    │       ├── email
    │       └── role
    │
    └──< posts (1:N)
            ├── user_id (FK)
            ├── parent_id (self FK)
            ├── security_key_id (FK)
            ├── title
            ├── content
            ├── author_name
            └── ...

security_keys
    │
    └──< posts (1:N)

contacts (독립)
security_key_requests (독립)
banned_ips (독립)
post_stats (1:1 with posts)
post_reports (N:1 with posts)
board_settings (독립)
```

### B. 주요 워크플로우

#### 게시글 작성 플로우
```
1. 사용자 로그인 확인
2. 게시글 작성 폼 열기
3. 제목, 내용 입력
4. "게시글 작성" 버튼 클릭
5. Frontend: 입력값 검증
6. Backend: create_post RPC 호출
   - 인증 확인
   - 보안 검증
   - 데이터 삽입
7. 성공 시 게시판 새로고침
8. 실패 시 에러 메시지 표시
```

#### 인증 플로우
```
1. /auth 페이지 접속
2. Google 로그인 또는 Email/Password 선택
3. Supabase Auth 처리
4. 성공 시:
   - handle_new_user 트리거 실행
   - profiles 자동 생성
   - 홈 페이지로 리다이렉트
5. 실패 시: 에러 메시지 표시
```

### C. 성능 벤치마크 (목표)

| 지표 | 목표 | 현재 |
|------|------|------|
| 페이지 로딩 (FCP) | < 1.5s | TBD |
| 페이지 로딩 (LCP) | < 2.5s | TBD |
| API 응답 시간 | < 500ms | TBD |
| 데이터베이스 쿼리 | < 100ms | TBD |

### D. 트러블슈팅 가이드

#### 세션 오류
- 증상: "session_not_found" 에러
- 해결: 로컬 세션 클리어 후 재로그인

#### RLS 접근 거부
- 증상: "permission denied" 에러
- 해결: RLS 정책 확인 및 함수 SECURITY DEFINER 설정

#### bcrypt 해싱 오류
- 증상: "crypt not found" 에러
- 해결: extensions.crypt 사용 및 search_path 설정
