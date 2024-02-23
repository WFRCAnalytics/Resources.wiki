## Development Multiple Screen Widths

Window: innerWidth Property

https://developer.mozilla.org/en-US/docs/Web/API/Window/innerWidth

`window.innerWidth` returns number in pixels of how wide the window is. When application loads, you can 

Sample:
```
if (window.innerWidth < 500) {
  expand.close = true;
}
```

As for thresholds, tailwindcss has recommended break points. 

sm | 640px | @media (min-width: 640px) { ... }
-- | -- | --
md | 768px | @media (min-width: 768px) { ... }
lg | 1024px | @media (min-width: 1024px) { ... }
xl | 1280px | @media (min-width: 1280px) { ... }
2xl | 1536px | @media (min-width: 1536px) { ... }

https://blog.logrocket.com/tailwind-css-dynamic-breakpoints-container-queries/

