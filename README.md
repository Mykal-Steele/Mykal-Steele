# Hi, I'm Oakar Oo ₍^. .^₎⟆

I'm a backend developer and a third-year CS student at KMUTT in Bangkok (Kruskal works too). I like the parts most people skip: APIs, databases, deploys, and the setup that keeps them running. I mostly write TypeScript with Express, Prisma and PostgreSQL, and ship it in Docker.

Right now I mentor 18 first-year students in Java at SIT-KMUTT and help build Uniloom with UniCorp. I'm also doing a business administration degree at University of the People on the side.

> [!TIP]
> I'm looking for a software engineering internship. My resume is at [oakar.dev/resume](https://oakar.dev/resume).

### Things I've made

<table>
  <tr>
    <td width="62%" valign="top">
      <b><a href="https://github.com/Mykal-Steele/CogniMax">CogniMax</a></b> <br />
      My summer research at KMUTT's IC2 Lab. Most chess engines assume you play perfectly. CogniMax guesses how a player at your rating would actually reply and goes for the fastest win. Against a human-like opponent it won in a median of 22 moves where Stockfish needed 27, over 4,120 games.
    </td>
    <td width="38%" valign="top"><a href="https://github.com/Mykal-Steele/CogniMax"><img src="https://oakar.dev/projects/cognimax/moves-to-win.webp" alt="Chart: CogniMax wins in fewer moves than Stockfish at every opponent rating" /></a></td>
  </tr>
  <tr>
    <td width="62%" valign="top">
      <b><a href="https://github.com/Mykal-Steele/ChronoChunk">ChronoChunk</a></b> <img src="https://github.com/Mykal-Steele/ChronoChunk/actions/workflows/tests.yml/badge.svg" alt="Tests" /><br />
      A Discord bot my classmates ask about course stuff. It searches about 183 hours of lectures and slides and tells you which slide or timestamp it used, and writes study guides and quizzes when exams are coming. Mostly people use it to TL;DR a busy channel though lol.
    </td>
    <td width="38%" valign="top"><a href="https://github.com/Mykal-Steele/ChronoChunk"><img src="https://oakar.dev/projects/chronochunk/study-guide.webp" alt="ChronoChunk in Discord writing a study guide and a system diagram" /></a></td>
  </tr>
  <tr>
    <td width="62%" valign="top">
      <b><a href="https://www.npmjs.com/package/create-adorex">create-adorex</a></b> <img src="https://img.shields.io/npm/v/create-adorex?style=flat-square&label=npm" alt="npm version" /> <img src="https://img.shields.io/npm/dy/create-adorex?style=flat-square&label=downloads" alt="downloads per year" /><br />
      <code>npm create adorex</code> and you get an Express + TypeScript + Prisma backend in one command. Our web dev class picked it up as the template.
    </td>
    <td width="38%" valign="top"><a href="https://www.npmjs.com/package/create-adorex"><img src="https://oakar.dev/projects/create-adorex/cover.webp" alt="create-adorex on npm" /></a></td>
  </tr>
  <tr>
    <td width="62%" valign="top">
      <b><a href="https://github.com/unishare-oss/uniloom">Uniloom</a></b> <img src="https://img.shields.io/github/last-commit/unishare-oss/uniloom?style=flat-square&label=updated" alt="last commit" /><br />
      A tracker where people plan and approve the work and coding agents build it. I'm one of three main contributors, and I did the invite links and the one-command setup that works on Windows, macOS and Linux.
    </td>
    <td width="38%" valign="top"><a href="https://github.com/unishare-oss/uniloom"><img src="https://oakar.dev/projects/uniloom/cover.webp" alt="Uniloom landing page" /></a></td>
  </tr>
</table>

### How my site runs

[oakar.dev](https://oakar.dev) is my own platform: my portfolio plus a few apps, like the practice site my Java students use.

<p align="center"><a href="https://oakar.dev"><img width="60%" src="https://oakar.dev/projects/adorio/cover.webp" alt="The oakar.dev portfolio home page" /></a></p>

It's lived on Render, DigitalOcean and Azure, and these days the whole thing is one Docker container on Northflank:

<br />

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://mermaid.ink/img/JSV7aW5pdDogeyd0aGVtZSc6J2Jhc2UnLCd0aGVtZVZhcmlhYmxlcyc6eydiYWNrZ3JvdW5kJzonI2ZmZmZmZicsJ3ByaW1hcnlDb2xvcic6JyNmNmY4ZmEnLCdwcmltYXJ5VGV4dENvbG9yJzonIzFmMjMyOCcsJ3ByaW1hcnlCb3JkZXJDb2xvcic6JyNkMGQ3ZGUnLCdsaW5lQ29sb3InOicjNTk2MzZlJywnY2x1c3RlckJrZyc6JyNmZmZmZmYnLCdjbHVzdGVyQm9yZGVyJzonIzA5NjlkYScsJ3RpdGxlQ29sb3InOicjMDk2OWRhJywnZWRnZUxhYmVsQmFja2dyb3VuZCc6JyNmZmZmZmYnLCd0ZXJ0aWFyeVRleHRDb2xvcic6JyMxZjIzMjgnLCdmb250RmFtaWx5JzonSGVsdmV0aWNhLCBBcmlhbCwgc2Fucy1zZXJpZicsJ2ZvbnRTaXplJzonMTVweCd9LCdmbG93Y2hhcnQnOnsnY3VydmUnOidiYXNpcycsJ3BhZGRpbmcnOjE0LCdub2RlU3BhY2luZyc6MzAsJ3JhbmtTcGFjaW5nJzo0NX19fSUlCmZsb3djaGFydCBMUgogICAgVihbIllvdSwgaW4gYSBicm93c2VyIl0pIC0tPnwib2FrYXIuZGV2InwgV1siQ2xvdWRmbGFyZSBXb3JrZXI8YnIvPjxzbWFsbD5zZW5kcyB5b3UgdG8gYSBoZWFsdGh5IGhvc3Q8L3NtYWxsPiJdCiAgICBXIC0tPiBORwogICAgc3ViZ3JhcGggQyBbIk9uZSBEb2NrZXIgY29udGFpbmVyIG9uIE5vcnRoZmxhbmsiXQogICAgICAgIGRpcmVjdGlvbiBUQgogICAgICAgIE5HWyJOZ2lueCJdIC0tPnwicGFnZXMifCBOWFsiTmV4dC5qczxici8-PHNtYWxsPnRoZSBzaXRlIHlvdSBzZWU8L3NtYWxsPiJdCiAgICAgICAgTkcgLS0-fCIvYXBpInwgRVhbIkV4cHJlc3M8YnIvPjxzbWFsbD50aGUgQVBJPC9zbWFsbD4iXQogICAgZW5kCiAgICBFWCAtLT4gREJbKCJNb25nb0RCIEF0bGFzIildCiAgICBQWyJnaXQgcHVzaCJdIC0tPiBHQVsiR2l0SHViIEFjdGlvbnM8YnIvPjxzbWFsbD5saW50LCBidWlsZCwgdGVzdHM8L3NtYWxsPiJdCiAgICBQIC0tPiBCWyJOb3J0aGZsYW5rIGJ1aWxkczxici8-PHNtYWxsPmEgbmV3IGltYWdlPC9zbWFsbD4iXQogICAgQiAtLi0-fCJkZXBsb3lzInwgQwo?bgColor=!ffffff&type=png&width=1100" />
  <img width="100%" src="https://mermaid.ink/img/JSV7aW5pdDogeyd0aGVtZSc6J2Jhc2UnLCd0aGVtZVZhcmlhYmxlcyc6eydiYWNrZ3JvdW5kJzonIzBkMTExNycsJ3ByaW1hcnlDb2xvcic6JyMxNjFiMjInLCdwcmltYXJ5VGV4dENvbG9yJzonI2U2ZWRmMycsJ3ByaW1hcnlCb3JkZXJDb2xvcic6JyMzMDM2M2QnLCdsaW5lQ29sb3InOicjOGI5NDllJywnY2x1c3RlckJrZyc6JyMwZDExMTcnLCdjbHVzdGVyQm9yZGVyJzonIzFmNmZlYicsJ3RpdGxlQ29sb3InOicjOWVjYmZmJywnZWRnZUxhYmVsQmFja2dyb3VuZCc6JyMwZDExMTcnLCd0ZXJ0aWFyeVRleHRDb2xvcic6JyNlNmVkZjMnLCdmb250RmFtaWx5JzonSGVsdmV0aWNhLCBBcmlhbCwgc2Fucy1zZXJpZicsJ2ZvbnRTaXplJzonMTVweCd9LCdmbG93Y2hhcnQnOnsnY3VydmUnOidiYXNpcycsJ3BhZGRpbmcnOjE0LCdub2RlU3BhY2luZyc6MzAsJ3JhbmtTcGFjaW5nJzo0NX19fSUlCmZsb3djaGFydCBMUgogICAgVihbIllvdSwgaW4gYSBicm93c2VyIl0pIC0tPnwib2FrYXIuZGV2InwgV1siQ2xvdWRmbGFyZSBXb3JrZXI8YnIvPjxzbWFsbD5zZW5kcyB5b3UgdG8gYSBoZWFsdGh5IGhvc3Q8L3NtYWxsPiJdCiAgICBXIC0tPiBORwogICAgc3ViZ3JhcGggQyBbIk9uZSBEb2NrZXIgY29udGFpbmVyIG9uIE5vcnRoZmxhbmsiXQogICAgICAgIGRpcmVjdGlvbiBUQgogICAgICAgIE5HWyJOZ2lueCJdIC0tPnwicGFnZXMifCBOWFsiTmV4dC5qczxici8-PHNtYWxsPnRoZSBzaXRlIHlvdSBzZWU8L3NtYWxsPiJdCiAgICAgICAgTkcgLS0-fCIvYXBpInwgRVhbIkV4cHJlc3M8YnIvPjxzbWFsbD50aGUgQVBJPC9zbWFsbD4iXQogICAgZW5kCiAgICBFWCAtLT4gREJbKCJNb25nb0RCIEF0bGFzIildCiAgICBQWyJnaXQgcHVzaCJdIC0tPiBHQVsiR2l0SHViIEFjdGlvbnM8YnIvPjxzbWFsbD5saW50LCBidWlsZCwgdGVzdHM8L3NtYWxsPiJdCiAgICBQIC0tPiBCWyJOb3J0aGZsYW5rIGJ1aWxkczxici8-PHNtYWxsPmEgbmV3IGltYWdlPC9zbWFsbD4iXQogICAgQiAtLi0-fCJkZXBsb3lzInwgQwo?bgColor=!0d1117&type=png&width=1100" alt="Your browser goes to oakar.dev, where a Cloudflare Worker sends you to a healthy host. On Northflank, one Docker container runs Nginx, which sends pages to Next.js and /api calls to Express. Express talks to MongoDB Atlas. A git push runs GitHub Actions and makes Northflank build and deploy a new image." />
</picture>

<br />

Nginx hands page requests to Next.js and `/api` calls to Express, and only Express talks to the database. If a host ever goes down, the Worker can send you somewhere else.

### Stuff I use

<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=ts,nodejs,express,bun,prisma,postgres,mongodb,docker,nginx,githubactions,cloudflare,java,py,arch&theme=light" />
  <img src="https://skillicons.dev/icons?i=ts,nodejs,express,bun,prisma,postgres,mongodb,docker,nginx,githubactions,cloudflare,java,py,arch" alt="TypeScript, Node.js, Express, Bun, Prisma, PostgreSQL, MongoDB, Docker, Nginx, GitHub Actions, Cloudflare, Java, Python, Arch Linux" />
</picture>

Up for talking backends, Linux setups (Arch btw), or anything in between. („• ֊ •„)♡

[oakar.dev](https://oakar.dev) · [Resume](https://oakar.dev/resume) · [LinkedIn](https://linkedin.com/in/oakaroo) · [X](https://x.com/kruskal_oakar) · me@oakar.dev · [buy me a coffee ☕](https://buymeacoffee.com/mykalstele4)
