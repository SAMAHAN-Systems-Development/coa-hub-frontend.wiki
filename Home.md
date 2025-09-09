**Welcome to the COA Hub wiki!**

This page will serve as the landing page for the other documentations prepared for this project. Be sure to check each one in order to align yourself with the proper code documentation, development, and structure.

## Quick Links
* [Frontend Repo](https://github.com/SAMAHAN-Systems-Development/coa-hub-frontend)
* [Backend Repo](https://github.com/SAMAHAN-Systems-Development/coa-hub-backend/)
* [Figma Link](https://www.figma.com/design/ungTrNwgGlsQT4Nr0FAAk9/SYSDEV-%7C-COA-Hub?node-id=10-2&t=Hp7lJ0WsUrUJj68h-1)

## Project Structure
```plaintext
├── app/
│         ├── (auth)/
│              ├──layout.tsx
│              └──login
│                  └──page.tsx
│         ├── (main)/
│              ├──layout.tsx
│              └──routeName
│                  └──page.tsx
│              └──[dynamicroute]
│                  └──page.tsx
│         ├── admin/
│              ├──layout.tsx
│              └──routeName
│                  └──page.tsx
│              └──[dynamicroute]
│                  └──page.tsx
│         ├── globals.css
│         ├── layout.tsx
│         └── page.tsx
├── lib/
│         ├── utils.ts
│         ├── api/
│              ├──mutations/
│              ├──services/
│              └──queries/
│         ├── config/
│         ├── hooks/
│         ├── types/
│              └── entities/
│              └── requests/
│         └── zod/
├── components/
│         ├── features/
│         ├── shared/
│         ├── layout/
│         └── ui/ [NEVER MODIFY THIS! IF NEED BE, PLEASE COMMUNICATE WITH THE DEV LEAD]
├── .eslintrc.json
├── .prettierrc
├── tailwind.config.ts
├── tsconfig.json
├── package.json
```
