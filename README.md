# Shadowcraft

A visual editor for layered CSS `box-shadow` values. Build a shadow with several layers, preview it live and copy the generated CSS. Built with Next.js, React and Tailwind CSS.

Live demo: https://shadowcraft-alpha.vercel.app

## Features

- Multiple shadow layers, each with horizontal and vertical offset, blur, spread, color, opacity and an inset toggle.
- Layer manager to add, remove and edit layers.
- Live preview of the result.
- Gallery of built-in presets (10 included).
- Generated CSS output with a one-click copy to the clipboard.

## Stack

Next.js (App Router), React, TypeScript, Tailwind CSS, Radix UI primitives, Framer Motion and Lucide icons.

## Run locally

```bash
npm install
npm run dev   # http://localhost:3000
```

## Structure

```
src/
  app/            # Next.js app shell
  components/     # shadow editor, layer manager, live preview, preset gallery, CSS output
  lib/            # types, presets and shadow to CSS helpers
```
