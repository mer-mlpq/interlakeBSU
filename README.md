# Interlake BSU Website

A website I made for the Black Student Union at Interlake High School. I met with the club leaders to figure out what they wanted on it, then planned the pages and built it.

**See it here:** https://mer-mlpq.github.io/interlakeBSU/

## What's on it

- The club's mission and vision
- Career resources for students
- Links to sign up and to the club's Instagram
- A newsletter sign-up
- A menu that works on phones and computers

## Built with

HTML, CSS and JavaScript. No framework. I used Vite to run it while working on it, and it's hosted on GitHub Pages.

## A bug worth remembering

The phone menu button was invisible on the live site. The icon paths started with `/`, which points to the root of the domain, but GitHub Pages puts this site inside `/interlakeBSU/`. Changing them to `../images/` fixed it.

## Run it yourself

```bash
git clone https://github.com/mer-mlpq/interlakeBSU.git
cd interlakeBSU
npm install
npm run dev
```

Then open the link it prints in the terminal.
