---
name: project-icon-api
description: Icon 컴포넌트 API — 기존 사용처가 size/title/kebab-case name을 쓰므로 모두 지원
metadata:
  type: project
---

Icon 컴포넌트(src/components/ui/Icon/Icon.tsx)는 하위 호환을 위해 다음을 지원한다.

- `size?: number` — 렌더링 크기(px). 기본값은 아이콘별 Figma 원본 크기.
- `title?: string` — deprecated, aria-label fallback으로 사용됨.
- `name` 에 kebab-case alias 포함: `'id-card'` → `'idCard'`, `'kakaobank-ai'` → `'kakaobankAI'`

**Why:** Card, Category, Searchbar, Thumbnail 등 기존 컴포넌트들이 `size={12}`, `size={20}`, `size={24}`, `title="..."`, `name="id-card"`, `name="kakaobank-ai"` 형식으로 Icon을 사용하고 있었다. Icon 디렉토리가 비어 있었던 것은 이전 구현이 없어서가 아니라 워킹 트리에서 삭제된 상태이기 때문이다.

**How to apply:** Icon props 변경 시 기존 alias와 size/title prop을 유지하거나, 변경 전에 기존 사용처를 모두 마이그레이션해야 한다.
