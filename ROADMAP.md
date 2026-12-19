# Slottr contributor roadmap

Make the booking flow predictable for hosts and guests across devices and time zones. These are open work proposals. Check the linked issue for current status before starting.

## Beginner

- [Write a first booking walkthrough for local development](https://github.com/Anasabubakar/slottr/issues/16) · [README.md](README.md)
- [Create a timezone QA checklist for booking pages](https://github.com/Anasabubakar/slottr/issues/17) · [apps/web](apps/web)
- [Review the setup guide for Windows users](https://github.com/Anasabubakar/slottr/issues/18) · [README.md](README.md)
- [Document how to change one translation locally](https://github.com/Anasabubakar/slottr/issues/19) · [packages/i18n](packages/i18n)

## Intermediate

- [Improve keyboard focus on the booking calendar](https://github.com/Anasabubakar/slottr/issues/20) · [apps/web](apps/web)
- [Check booking form validation at mobile widths](https://github.com/Anasabubakar/slottr/issues/21) · [apps/web](apps/web)
- [Test confirmation email rendering with long event names](https://github.com/Anasabubakar/slottr/issues/22) · [packages/emails](packages/emails)
- [Add a daylight saving boundary test for availability](https://github.com/Anasabubakar/slottr/issues/23) · [packages/features](packages/features)

## Advanced

- [Cover rescheduling into an occupied time slot](https://github.com/Anasabubakar/slottr/issues/24) · [packages/features](packages/features)
- [Exercise simultaneous booking requests for one slot](https://github.com/Anasabubakar/slottr/issues/25) · [packages/trpc](packages/trpc)

## How changes ship

A version tag runs checks and prepares a source-only draft. Verify the migration steps and booking flow with a disposable database before publishing.

[Contributing](CONTRIBUTING.md) · [Release history](https://github.com/Anasabubakar/slottr/releases) · [Current work](https://github.com/Anasabubakar/slottr/issues)
