# Haseel redesign handoff

This Make workspace runs an isolated preview of the redesign. Open its Preview panel, or run `pnpm install` and `pnpm dev` from a local copy of this workspace. The preview does not submit waitlist data.

`public/haseel-redesign.patch` contains the landing-page commit for the separate **Haseel GitHub repository**, not for the Make Vite starter. You can copy it from Make’s code view or request `/haseel-redesign.patch` from the running Make preview.

To use it in a clean local checkout of `Leenabintmohammed/haseel`:

```sh
git status --short --branch
git switch -c premium-product-led-redesign 293ae252cd4e051e7f4b15baa196dac1bf6253aa
git am /path/to/haseel-redesign.patch
npm ci --legacy-peer-deps
npm run dev
```

Use a different, unused local branch name if the requested branch already exists. `REDESIGN.md` in the applied patch explains staging Supabase setup and verification. No production deployment is required.
