# yiihann.github.io

Personal website for Yihan Zhou, hosted at [yiihann.github.io](https://yiihann.github.io).

## About

This site includes my bio, work experience, data science & ML projects, and a personal photo gallery.

## Local Development

1. **Install Hugo** (Extended version):
   ```bash
   brew install hugo
   ```

2. **Clone the repository**:
   ```bash
   git clone https://github.com/yiihann/yiihann.github.io.git
   cd yiihann.github.io
   ```

3. **Install dependencies**:
   ```bash
   pnpm install
   hugo mod download
   ```

4. **Run the development server**:
   ```bash
   hugo server
   ```

5. **View the site**: Open [http://localhost:1313](http://localhost:1313)

## Project Structure

- `content/` - Site content (bio, projects, experience, photos)
- `data/authors/` - Author profile information
- `config/` - Hugo configuration files
- `static/` - Static assets (images, PDFs, etc.)
- `assets/` - Processed assets (media files)
- `layouts/` - Custom layout templates

## Building

```bash
hugo --minify && pnpm run pagefind
```

The generated site will be in the `public/` directory.

## Deployment

Automatically deployed to GitHub Pages via GitHub Actions on push to `main`.

## Stack

Built with [Hugo](https://gohugo.io/) + [HugoBlox](https://hugoblox.com/), styled with Tailwind CSS v4, and indexed with Pagefind for search.

## License

Content © Yihan Zhou. All rights reserved.

---

**Contact**: [yihan.zhou427@gmail.com](mailto:yihan.zhou427@gmail.com) | [GitHub](https://github.com/yiihann) | [LinkedIn](https://www.linkedin.com/in/yihan-zhou-zoe020427/)
