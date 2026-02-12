# Vite ENV Switcher

English | [简体中文](./README.zh-CN.md)

## Why this plugin?

In the Vite projects, environment variables are usually loaded and injected through env files at startup and cannot be switched. This plugin allows developers to switch between different environment variables in the development environment to facilitate debugging against different backend environments (development, staging, production, etc.) during development.

Notes: This plugin can read the `.env.production`, but don't recommand you switch to production environment in development mode!  We cannot afford any problems if you do it.

## How to use?

### Install

You can use  `npm`, `yarn` and `pnpm`(recommanded) to install this plugin.

```bash
npm install vite-apiswitcher --save-dev
# or 
pnpm add vite-apiswitcher -D
```

This is only work in **vite** project. If your project uses webpack or rebuild or any other else, please do not install it.

## Project Structure

The project is monorepo structure, contains two packages and one docs folder:
- `plugin`: The core vite plugin code.
- `playground`: A vite project to test the plugin.
- `docs`: The documentation files.

## Contributing

Feel free to open issues or submit pull requests for any bugs or feature requests. Your contributions are welcome!