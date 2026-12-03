# juyoungk.github.io — Juyoung Kim portfolio site

Static site: portfolio home + all publication PDFs + cover figures + CV.
Everything uses **relative links**, so it works unchanged once hosted.

```
index.html              ← portfolio home page (텍스트는 여기서 수정)
images/*                ← 홈 화면에 쓰이는 사진/figure (hero, gallery)
publications/*.pdf      ← all paper + proceedings PDFs
figures/*               ← journal cover figures (LPR, Adv. Mater.)
.nojekyll               ← tells GitHub Pages to serve files as-is

cv.pdf                  ← 레쥬메: 공개 사이트에 올리지 않음 (업로드 대상에서 제외)
```

## 텍스트(단어) 수정하기

수정은 **`index.html`** 파일 하나에서만 하면 됩니다. 코드 에디터(VS Code
추천) 또는 TextEdit의 *일반 텍스트 모드*로 열고 `Cmd+F`로 바꿀 문장을 찾아
고친 뒤 저장하세요. 이미지는 이제 `images/` 폴더의 바깥 파일이라, 예전처럼
긴 base64 덩어리가 없어 편집이 쉽습니다. 사진을 바꾸려면 `images/` 안의 같은
이름 파일을 교체하면 됩니다.

> ⚠️ **cv.pdf 는 업로드하지 마세요.** 사이트에서 링크하지 않지만, 파일을
> 올리면 `juyoungk.github.io/cv.pdf` 로 직접 접근될 수 있습니다. 아래 업로드
> 단계에서 `cv.pdf` 는 빼고 올리세요.

Final public URL: **https://juyoungk.github.io/**
PDF example: https://juyoungk.github.io/publications/2009-Kim-OE-2D-relocatable-microfiber-PC-resonator.pdf

---

## Publish (one-time setup)

**Option A — github.com website (no command line)**

1. Go to https://github.com/new and create a repository named exactly
   **`juyoungk.github.io`** (must match your username). Set it **Public**.
2. On the new repo page click **uploading an existing file**.
3. Drag in the contents of *this `site/` folder* — `index.html`,
   the `publications/` and `figures/` folders, and `.nojekyll`.
   **Do not include `cv.pdf`.** (Upload the files/folders themselves,
   not the `site` folder around them.)
4. Click **Commit changes**.
5. Settings → Pages → confirm Source = "Deploy from a branch", branch `main`, `/root`.
6. Wait ~1 minute, then open **https://juyoungk.github.io/**.

**Option B — command line (git)**

```bash
cd "/Users/juyoungkim/Documents/Project/Portfolio/site"
git init
git add -A
git commit -m "Portfolio site: publications, figures, CV"
git branch -M main
git remote add origin https://github.com/juyoungk/juyoungk.github.io.git
git push -u origin main
```
Then enable Pages under the repo's Settings → Pages (branch `main`).

---

## Updating later

Replace a file (e.g. swap `cv.pdf`) and re-upload / `git push`. The URL stays the same.

## Note on hosting published PDFs

These are your own authored/co-authored papers. Most publishers permit authors
to post accepted versions on a personal academic page; a few restrict the final
typeset PDF. If you'd rather be cautious for any specific journal, replace that
PDF with the publisher DOI link in `index.html` — tell me which and I'll switch it.
