# PAWEN Awards

The event website brings together award nominations, speakers, winners, the summit programme and travel information. The nomination flow guides visitors through their own details, the nominee’s details and the story behind the nomination.

## Follow a nomination through the code

A validation error can belong to a step the visitor has already left. The form uses the field name returned by the server to find the step that needs attention.

1. The [nomination dialog](components/nomination/nomination-form-dialog.tsx) coordinates the steps and submission state. SWR loads country options from the [countries route](app/api/countries/route.ts).
2. The [server action](app/nominations/actions.ts) reads the form fields and optional supporting file, then validates the submission against the [Zod schema](lib/nomination-schema.ts).
3. The dialog maps server errors back to the relevant step. Valid submissions go through the [Jotform integration](lib/jotform.ts).

## Run locally

Use Node.js 22 and pnpm. From the repository root, run

```sh
pnpm install
pnpm dev
```

Open [the homepage](http://localhost:3000) or [nominations](http://localhost:3000/nominations).

### Service configuration

Keep credentials in an untracked `.env.local` file. Restart the development server after changing it.

| Integration | Configuration |
| --- | --- |
| [Contentful](lib/contentful.ts) | Set `CONTENTFUL_SPACE_ID` and `CONTENTFUL_ACCESS_TOKEN`. The environment defaults to `master` unless you set `CONTENTFUL_ENVIRONMENT`. |
| Jotform | Leave `JOTFORM_API_KEY` unset for UI review. To test delivery, set both `JOTFORM_API_KEY` and `JOTFORM_FORM_ID` for a dedicated test form. The integration has a default form ID. |

## Verify changes

Run `pnpm lint` and `pnpm build`. For a manual check, enter sample details, advance a step and go back. Confirm that the earlier answers remain available. With a test form configured, check that validation errors point to the correct step and a successful submission displays confirmation.
