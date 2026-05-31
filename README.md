# 🧠 ai-knowledge-vault

개인 위키이자 지식 저장소. **Obsidian**으로 메모를 쓰고 **[Quartz](https://quartz.jzhao.xyz)**로 GitHub Pages에 발행합니다.

- 노트 원본(Markdown)은 [`content/`](./content) 안에 있습니다.
- 노트끼리는 `[[위키링크]]`로 연결하고, 분류는 태그로 합니다.
- `main` 브랜치에 푸시하면 GitHub Actions가 빌드해 자동 배포합니다.

## ✍️ 편집 (Obsidian)

1. Obsidian에서 **"기존 폴더를 vault로 열기"** → 이 저장소의 `content/` 폴더 선택.
2. 자유롭게 작성. `[[`를 입력하면 다른 노트 자동완성이 뜹니다.
3. 변경사항을 커밋하고 `main`에 반영.

## 🚀 발행 (GitHub Pages) — 최초 1회 설정

1. 이 브랜치를 `main`에 병합합니다.
2. GitHub 저장소 **Settings → Pages → Build and deployment → Source** 를 **"GitHub Actions"** 로 설정합니다.
3. 이후 `main`에 푸시할 때마다 자동 배포됩니다.

배포 주소: **https://ksh0660.github.io/ai-knowledge-vault**

> baseUrl을 바꾸려면 [`quartz.config.yaml`](./quartz.config.yaml)의 `baseUrl`을 수정하세요. (커스텀 도메인 사용 시에도 동일)

## 🖥️ 로컬 미리보기 (선택)

```bash
npm ci
npx quartz plugin install   # 최초 1회
npx quartz build --serve    # http://localhost:8080
```

## 📁 구조

```
content/        # 노트 원본 (= Obsidian vault)
  index.md      # 홈
  daily/        # 데일리 노트
  thoughts/     # 생각 · 아이디어
  notes/        # 정리된 지식 노트
  templates/    # 템플릿 (발행 제외)
quartz/         # Quartz 프레임워크
quartz.config.yaml  # 사이트 설정 (제목/색상/플러그인 등)
```

자세한 작성 규칙은 [이 저장소 사용법](./content/notes/사용법.md) 노트를 참고하세요.
