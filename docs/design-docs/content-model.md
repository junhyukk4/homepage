# Content Model

## Project
```ts
type Project = {
  title: string;
  summary: string;
  domain: string;
  methods: string[];
  tools: string[];
  result: string;
  contribution: string;
  links?: { label: string; href: string }[];
};
```

## Publication
```ts
type Publication = {
  title: string;
  authors: string;
  venue?: string;
  year?: string;
  status?: "published" | "submitted" | "manuscript" | "in-preparation";
  link?: string;
};
```
