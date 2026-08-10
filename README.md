# Tiger Agency

A modern Astro + TypeScript website for Tiger Agency, with responsive layouts,
lightweight scroll animation, English/Chinese language switching, and an
optional Zendesk Messaging integration.

## Local development

Install [Node.js LTS](https://nodejs.org/), then run:

```bash
npm install
npm run dev
```

Open `http://localhost:4321`.

## Commands

| Command | Action |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Create a production build in `dist/` |
| `npm run preview` | Preview the production build |

## Zendesk Messaging

Copy `.env.example` to `.env` and add the key from **Zendesk Admin Center →
Messaging → Installation**:

```env
PUBLIC_ZENDESK_KEY=your_widget_key
```

Without a Zendesk key, the chat button falls back to an email support link.

## Inquiry form

Set `PUBLIC_INQUIRY_FORM_ENDPOINT` to a Formspree, Basin, or compatible HTTPS
form endpoint. Until it is configured, `/contact-us` validates the inquiry and
opens a pre-filled email to `info@tigeragency.us` so submissions are not
silently discarded.
