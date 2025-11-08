# Repository Guidelines

## Project Structure & Module Organization
Server work happens inside `ruoyi-flex`, a Maven multi-module workspace covering `ruoyi-admin` (Spring Boot entry), `ruoyi-modules` (business packages `ruoyi-system`, `ruoyi-generator`, `ruoyi-job`, `ruoyi-demo`), and shared cores in `ruoyi-common`/`ruoyi-extra` (`ruoyi-monitor`, `ruoyi-powerjob-server`, `ruoyi-easyretry-server`). Docs and assets live in `doc/`, `home/`, and `image/`, while `logs/` and `target/` stay disposable. Front ends are `ruoyiflex-elementplus-ts` (Vue console) and `RuoYi-App` (UniApp client).

## Build, Test, and Development Commands
- `mvn -pl ruoyi-admin -am clean package -DskipTests`: backend build across modules.
- `mvn -pl ruoyi-admin spring-boot:run -Dspring-boot.run.profiles=dev`: dev server via `application-dev.yml`; run `mvn -pl ruoyi-admin test` before pushing.
- `npm --prefix ruoyiflex-elementplus-ts install && npm --prefix ruoyiflex-elementplus-ts run dev`: install deps + hot reload.
- `npm --prefix ruoyiflex-elementplus-ts run build:prod` / `run lint:eslint`: prod bundle + lint gate.
- `npx --prefix ruoyiflex-elementplus-ts vitest run --coverage`: Vitest suite with coverage.
- `RuoYi-App`: run via HBuilderX or the UniApp CLI (`manifest.json`) for H5/mini-program builds.

## Coding Style & Naming Conventions
Stick to Java 21, 4-space indentation, Lombok logging, and `com.ruoyi` packages; suffix services with `Service`, mappers with `Mapper`, controllers with `Controller`, colocate DTO/VOs per module, and lean on MyBatis-Flex builders over handwritten SQL. Vue files use `<script setup lang="ts">`, PascalCase components, kebab-case routes, `useXxxStore` Pinia factories, shared UnoCSS tokens in `src/styles`, and should be formatted with Prettier or the IDE.

## Testing Guidelines
Back-end tests stay under each module’s `src/test/java`, mirror production packages, end with `*Tests`, and use `@SpringBootTest` + `@AutoConfigureMockMvc` for full slices or `@DataJpaTest`/`@MybatisTest` for persistence. Seed data via `src/test/resources/sql` and keep coverage ≥80% on security, tenancy, and billing flows. Vue specs live beside components as `*.spec.ts` using Vitest + Vue Test Utils while mocking Axios through `src/api/request`; track UniApp manual checks in `docs/test-scenarios.md`.

## Commit & Pull Request Guidelines
History favors concise, enumerated subjects such as `1. 添加多数据源支持；2. 添加对二维码的支持`; keep that voice or prefix with `feat/fix/chore` plus the module. Scope commits narrowly, reference requirement IDs, and describe schema or script updates in the body. PRs must list touched modules, verification commands, and UI evidence; use `feat/<ticket>-<summary>` branches, rebase before review, and tag the maintainer for the backend, Vue, or UniApp surface.

## Security & Configuration Tips
Keep credentials out of Git and inject them via `ruoyi-admin/src/main/resources/application-*.yml`; never store live values in `application-prod.yml`, `mybatis-flex.config`, or front-end `.env` files. Keep `docs/3.architecture/architecture.md` current, reuse Sa-Token interceptors, sanitize uploads through the MinIO adapters, and rotate OSS/SMS/JWT keys via your deployment system.
