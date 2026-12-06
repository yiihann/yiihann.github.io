---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '4rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: |
        Hi there, I'm Yihan - thanks for stopping by!

        I'm a Machine Learning Engineer at [TikTok](https://www.tiktok.com/), working on recommendations for live shopping. Most of my work is about helping new and smaller creators get discovered: using multimodal large language models to understand what makes a creator's livestreams good, bringing people's short-video interests into live-shopping recommendations, and exploring generative recommendation with LLMs.

        Before TikTok, I was a data scientist at [McKinsey & Company](https://www.mckinsey.com/), on the [People & Organizational Performance (POP)](https://www.mckinsey.com/capabilities/people-and-organizational-performance/how-we-help-clients) team, building LLM-powered tools for workforce analytics. Earlier, I worked on ML and data systems in battery manufacturing R&D, generative AI, and quantitative finance. Across these settings, I've enjoyed turning what a model learns into something people can actually use.

        I always enjoy meeting new people and hearing what they're working on - feel free to [reach out and say hi](mailto:yihan.zhou427@gmail.com)!
      # Call-to-action button under the biography
      button:
        text: Download Resume
        url: uploads/resume.pdf
      headings:
        about: 'About Me'
        education: ''
    design:
      # Gradient Mesh background adapts to the theme colors
      background:
        gradient_mesh:
          enable: true
      # Name heading size: xs, sm, md, lg (default), xl
      name:
        size: md
      # Avatar size: small (150px), medium (200px), large (320px), xl, xxl; shape: circle, square, rounded
      avatar:
        size: medium
        shape: circle
      # Education is shown (with descriptions and links) in the resume section below
      show_education: false
  # Experience and Education in the same two-column layout as the bio
  # (local block: layouts/_partials/hbx/blocks/resume-cv)
  - block: resume-cv
    id: resume
    content:
      username: me
      sections: [experience, education]
---
