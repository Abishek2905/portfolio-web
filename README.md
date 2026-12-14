# Portfolio Web

Frontend application for the Portfolio Platform, built with Next.js, React, and TypeScript.

This repository contains the independently executable web application. It is being developed incrementally as the user-facing component of the Portfolio Platform.

## 1. Current Implementation

The application currently includes:

- Next.js App Router with TypeScript.
- React and Tailwind CSS.
- A starter homepage.
- Automated homepage tests using Vitest and React Testing Library.
- ESLint for static analysis.
- Production build support through Next.js.
- Reproducible dependency installation using npm and a committed lockfile.
- Multi-stage Docker containerization for local production-mode execution.
- Next.js standalone output for a focused container runtime.
- Non-root container execution using the Node.js image's `node` user.

**Not implemented yet:** Portfolio-specific UI features, backend API integration, authentication, or production deployment orchestration.

The application can currently run independently using either the local Node.js toolchain or Docker.

## 2. Prerequisites

| Tool | Requirement | Purpose |
|---|---|---|
| Git | Recent supported version | Clone the repository |
| Node.js | 24.21.0 | JavaScript runtime specified in `.nvmrc` |
| npm | Version supplied with the compatible Node.js installation | Dependency management |
| nvm | Recommended | Manage Node.js versions |
| Docker | Docker Engine or Docker Desktop with Linux container support | Container build and execution |
| curl | Optional | Verify HTTP responses |

Node.js and npm are required for local, non-containerized development. They do not need to be installed on the host when building and running the application exclusively through Docker.

### Installing prerequisites

**macOS and Linux**

Install Git using your preferred package manager.

Install nvm using the [official nvm installation instructions](https://github.com/nvm-sh/nvm#install--update-script).

Once nvm is available, the project's `.nvmrc` file can be used to install the required Node.js version.

For container execution, install Docker Desktop or a compatible Docker Engine installation using the [official Docker documentation](https://docs.docker.com/get-docker/).

**Windows**

Install Git using the [official Git installation instructions](https://git-scm.com/install/).

Install Node.js using the [official Node.js downloads](https://nodejs.org/en/download) or a Windows-compatible version manager.

The `nvm-sh/nvm` project is intended for Unix-like shells. Windows developers should use an appropriate Windows version manager or install the required Node.js version directly.

For Docker-based execution, install Docker Desktop with a supported Linux container backend.

### Verify prerequisites

For local Node.js development:

```bash
git --version
node --version
npm --version
```

The expected Node.js version is `v24.21.0`.

For Docker:

```bash
docker --version
docker info
```

Ensure the Docker daemon is available before attempting to build or run containers.

## 3. Clone and Install

Clone the repository:

```bash
git clone https://github.com/Abishek2905/portfolio-web.git
cd portfolio-web
```

If using nvm:

```bash
nvm install
nvm use
```

Install dependencies:

```bash
npm ci
```

`npm ci` installs dependencies using the committed `package-lock.json`, providing a reproducible dependency tree.

Unlike `npm install`, it requires the manifest and lockfile to be consistent and does not update them.

For Docker-only execution, host-side `npm ci` is unnecessary because dependencies are installed inside the Docker build.

## 4. Environment Configuration

The current application does not require any custom application-specific environment variables.

No `.env` file is necessary to run the existing frontend.

Environment variables will be documented when functionality requiring them is introduced.

Next.js distinguishes between server-side environment variables and variables intentionally exposed to browser code using the `NEXT_PUBLIC_` prefix.

Do not commit secrets, tokens, or credentials. Never place sensitive credentials in public browser environment variables.

### Docker runtime environment

The production container defines:

```dockerfile
ENV NODE_ENV=production
```

The Next.js standalone server uses port `3000` by default.

The Dockerfile also declares:

```dockerfile
EXPOSE 3000
```

`EXPOSE` documents the intended container port. It does not publish that port on the host.

Port publishing is configured separately using `docker run -p`.

Future application-specific configuration should remain environment-driven.

Do not embed credentials into Dockerfiles or production images.

For Next.js, variables exposed through `NEXT_PUBLIC_` can be incorporated into client-side output during the build. Runtime environment-variable injection should not be assumed to change values already compiled into browser assets.

## 5. Run the Development Server

Start the application:

```bash
npm run dev
```

Open:

http://localhost:3000/

The application currently displays the Next.js starter homepage.

To verify the HTTP response from another terminal:

```bash
curl -I http://localhost:3000/
```

Expected status:

```text
HTTP/1.1 200 OK
```

Stop the development server using `Ctrl+C`.

This development workflow does not require Docker.

## 6. Code Quality and Testing

Run ESLint:

```bash
npm run lint
```

Run automated tests:

```bash
npm test
```

The current tests verify that the starter homepage renders its expected heading and provides a documentation link.

These are bootstrap tests; additional component and integration tests will be added alongside portfolio-specific functionality.

### Baseline validation

The following commands are expected to complete successfully:

```bash
npm run lint
npm run build
npm test
```

During PORT-14 validation:

- ESLint completed without errors.
- The Next.js production build completed successfully.
- TypeScript validation completed successfully.
- Vitest completed with 2 passing tests across 1 test file.

These results describe the validated PORT-14 baseline, not a guarantee that future changes will pass automatically.

## 7. Production Build

Generate an optimized production build:

```bash
npm run build
```

The build includes Next.js compilation and TypeScript validation.

### Standalone output

The project configures Next.js standalone output in `next.config.ts`:

```typescript
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  output: "standalone",
};

export default nextConfig;
```

With standalone output enabled, Next.js generates a deployment-oriented server bundle under:

```text
.next/standalone/
```

The standalone output includes a generated `server.js` entry point and the traced runtime files and dependencies required by the server.

A standalone build does not automatically place all public and compiled static assets into that deployment directory.

The Dockerfile handles these assets separately.

### Run the standalone production build locally

With `output: "standalone"` enabled, the intended production entry point is the generated `server.js`.

First, generate the production build:

```bash
npm run build
```

Prepare the standalone directory with its static assets:

```bash
cp -R public .next/standalone/public
mkdir -p .next/standalone/.next
cp -R .next/static .next/standalone/.next/static
```

Start the standalone server:

```bash
node .next/standalone/server.js
```

Open:

http://localhost:3000/

Verify the HTTP response:

```bash
curl -i http://localhost:3000/
```

Expected status:

```text
HTTP/1.1 200 OK
```

Stop the server using `Ctrl+C`.

The repository's `npm run start` script invokes `next start`, which belongs to the standard Next.js production-server workflow rather than the standalone deployment workflow.

For PORT-14, use the documented Docker container or the standalone `server.js` entry point.

These commands describe local production-mode execution. The manual standalone startup path has not been independently validated as part of PORT-14; the Docker-based standalone execution has been validated.

These commands do not constitute a production cloud deployment.

## 8. Docker Containerization

PORT-14 adds a multi-stage Docker build for the Next.js application.

The container runs the compiled standalone server using the official Node.js 24 slim image.

### Docker build architecture

The Dockerfile uses three stages:

| Stage | Responsibility |
|---|---|
| `deps` | Install locked npm dependencies |
| `builder` | Compile the Next.js application |
| `runner` | Execute the compiled standalone application |

The stages separate dependency installation, compilation, and runtime execution.

The final runtime stage does not copy the complete development environment.

### Dependency stage

The `deps` stage:

- Uses `node:24-slim`.
- Sets `/app` as the working directory.
- Copies `package.json` and `package-lock.json`.
- Executes `npm ci`.

Development dependencies remain available during compilation.

### Builder stage

The `builder` stage:

- Uses `node:24-slim`.
- Copies dependencies from the `deps` stage.
- Copies the application source from the Docker build context.
- Executes `npm run build`.
- Generates the Next.js standalone output.

### Runtime stage

The `runner` stage:

- Uses `node:24-slim`.
- Sets `NODE_ENV=production`.
- Runs as the predefined non-root `node` user.
- Copies the Next.js standalone server bundle.
- Copies `.next/static` assets.
- Copies the `public` directory.
- Exposes port `3000`.
- Starts the application with `node server.js`.

Runtime files copied from the builder are assigned to UID/GID `1000:1000`.

This follows a least-privilege approach by avoiding root execution for the application process.

### Dockerfile

The PORT-14 Dockerfile is:

```dockerfile
FROM node:24-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:24-slim AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:24-slim AS runner
WORKDIR /app
ENV NODE_ENV=production
USER node
COPY --from=builder --chown=1000:1000 /app/.next/standalone ./
COPY --from=builder --chown=1000:1000 /app/.next/static ./.next/static
COPY --from=builder --chown=1000:1000 /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

The Dockerfile is located at the root of the `portfolio-web` repository.

### Build-context exclusions

The repository includes a `.dockerignore` file to exclude unnecessary or potentially sensitive local files.

Examples include:

- Local `node_modules`.
- Previous `.next` output.
- Git metadata.
- Local environment files.
- Logs and temporary files.
- Test and coverage reports.
- Local editor settings.

The exclusion of local `node_modules` is particularly important because dependencies installed on macOS may contain platform-specific binaries incompatible with the Linux container.

### Build the image

From the repository root, run:

```bash
docker build --progress=plain -t portfolio-web:port14 .
```

The final `.` specifies the current repository directory as the Docker build context.

Docker reads the Dockerfile, applies `.dockerignore`, installs dependencies, generates the production build, and assembles the runtime image.

### Verify the image

```bash
docker images portfolio-web
```

The locally validated PORT-14 image was tagged:

```text
portfolio-web:port14
```

The initial build reported an image size of approximately 404 MB.

Image size is an observation from the initial local build, not a fixed requirement or established optimization target.

### Start the container

Run:

```bash
docker run --rm -d \
  --name portfolio-web-test \
  -p 3000:3000 \
  portfolio-web:port14
```

Command behavior:

- `--rm` removes the container automatically after it stops.
- `-d` runs the container in detached mode.
- `--name` assigns a recognizable container name.
- `-p 3000:3000` publishes the container's port 3000 on the host.

Open:

http://localhost:3000/

Ensure host port 3000 is available before starting the container.

### Verify container startup

```bash
docker ps --filter name=portfolio-web-test
```

Inspect the logs:

```bash
docker logs portfolio-web-test
```

Expected behavior:

- The container remains running.
- Next.js reports a successful startup.
- The application listens on port 3000.

The initial PORT-14 validation ran Next.js 16.4.3 successfully inside the container.

### Verify the HTTP response

Run:

```bash
curl -i http://localhost:3000/
```

Expected result:

```text
HTTP/1.1 200 OK
```

For a concise status-only check:

```bash
curl -s -o /dev/null \
  -w "HTTP Status: %{http_code}\n" \
  http://localhost:3000/
```

Expected output:

```text
HTTP Status: 200
```

The baseline application currently returns the Next.js starter homepage.

### Verify compiled static assets

The HTML generated by Next.js references compiled assets under:

```text
/_next/static/
```

To validate a compiled asset, obtain a current asset path from the HTML response and request it directly.

An example asset observed during PORT-14 validation was:

```bash
curl -s -o /dev/null \
  -w "CSS HTTP Status: %{http_code}\n" \
  http://localhost:3000/_next/static/chunks/2ipgrgby07wkg.css
```

Expected result for an asset generated by the current image:

```text
CSS HTTP Status: 200
```

Next.js asset filenames can change between builds. Do not assume an earlier asset filename will remain valid after rebuilding.

### Verify public assets

The current repository includes a `public` directory.

Verify that its assets are available:

```bash
curl -s -o /dev/null \
  -w "Public Asset HTTP Status: %{http_code}\n" \
  http://localhost:3000/next.svg
```

Expected output:

```text
Public Asset HTTP Status: 200
```

### Verify non-root execution

Run:

```bash
docker exec portfolio-web-test id
```

The expected runtime identity is the Node.js image's `node` user:

```text
uid=1000(node) gid=1000(node)
```

The application is not expected to run as root.

### Inspect runtime contents

Run:

```bash
docker exec portfolio-web-test \
  sh -c 'ls -la /app && ls -la /app/.next'
```

The runtime should contain the necessary standalone artifacts, including:

- `/app/server.js`
- `/app/package.json`
- `/app/node_modules`
- `/app/.next/server`
- `/app/.next/static`
- `/app/public`

The `node_modules` directory is expected because standalone output includes traced runtime dependencies.

Its presence does not imply that all development dependencies have been copied.

### Verify development dependency exclusion

Check that TypeScript is not installed under the final runtime's main dependency directory:

```bash
docker exec portfolio-web-test sh -c \
  'test ! -d /app/node_modules/typescript && echo "PASS: TypeScript not present" || echo "CHECK: TypeScript present"'
```

The validated PORT-14 image reported:

```text
PASS: TypeScript not present
```

This is a targeted dependency check, not a complete software bill of materials or security audit.

### Verify the production environment

Run:

```bash
docker exec portfolio-web-test \
  sh -c 'echo "NODE_ENV=$NODE_ENV"'
```

Expected output:

```text
NODE_ENV=production
```

### Stop the container

Run:

```bash
docker stop portfolio-web-test
```

Verify that it has stopped:

```bash
docker ps --filter name=portfolio-web-test
```

If the container was started with `--rm`, Docker removes it automatically after shutdown.

Verify removal:

```bash
docker ps -a --filter name=portfolio-web-test
```

The stopped container should no longer be listed.

If the container was started without `--rm`, remove it manually after stopping:

```bash
docker rm portfolio-web-test
```

### Docker validation summary

The initial PORT-14 local validation confirmed:

| Check | Result |
|---|---|
| Multi-stage image build | PASS |
| Next.js standalone startup | PASS |
| HTTP homepage response | PASS — 200 OK |
| Compiled CSS asset | PASS — 200 OK |
| Public asset | PASS — 200 OK |
| Non-root runtime identity | PASS — UID 1000 |
| Production environment | PASS |
| TypeScript absent from checked runtime dependency path | PASS |
| Standalone runtime file structure | PASS |
| Container shutdown and cleanup | PASS |

These checks establish the baseline local container behavior.

They do not demonstrate integrated Web-to-API connectivity, production deployment readiness, or advanced application health monitoring.

Those capabilities belong to later Portfolio Platform work.

## 9. Dependency Security

Audit the complete dependency tree:

```bash
npm audit
```

Audit production dependencies:

```bash
npm audit --omit=dev
```

Security findings should be reviewed before applying dependency changes.

Do not automatically use `npm audit fix --force`, as it can introduce incompatible dependency updates.

Dependency remediation should be tracked separately from unrelated application or documentation changes.

### Container security considerations

The Docker runtime uses the non-root `node` account.

The multi-stage build keeps build-time tooling separate from the final runtime.

The runtime uses the standalone server bundle rather than copying the full build environment.

These controls reduce unnecessary runtime exposure, but they do not eliminate vulnerabilities in the base image, Node.js runtime, or application dependencies.

Future security verification may include:

- Container image vulnerability scanning.
- Base image patch updates.
- Runtime dependency review.
- Image provenance and software bill of materials checks.
- Runtime hardening appropriate to the deployment environment.

These additional checks are not claimed as completed under PORT-14.

## 10. Troubleshooting

### Incorrect Node.js version

Verify:

```bash
node --version
```

If using nvm, run `nvm install` followed by `nvm use` from the repository root.

### Dependency installation fails

Verify that Node.js and npm are installed and that `package.json` and `package-lock.json` are present.

Review the reported error before modifying the lockfile.

For Docker builds, inspect the output of the `npm ci` stage.

### Port 3000 is already in use

Stop the existing server, or start the application on another development port:

```bash
npm run dev -- -p 3001
```

For Docker, publish the container on a different host port:

```bash
docker run --rm -d \
  --name portfolio-web-test \
  -p 3001:3000 \
  portfolio-web:port14
```

Then open:

http://localhost:3001/

The container continues listening on port 3000.

### Production server fails to start

Ensure the production build completed successfully:

```bash
npm run build
```

For the standalone workflow, start the generated server using the instructions in Section 7.

For the containerized standalone workflow, use the Docker command documented in Section 8.

Inspect container logs:

```bash
docker logs portfolio-web-test
```

### Standalone output is missing

Ensure `next.config.ts` includes:

```typescript
output: "standalone",
```

Rebuild the application:

```bash
npm run build
```

Confirm the output directory exists:

```bash
ls -la .next/standalone
```

For Docker, rebuild the image after configuration changes.

### Static assets return 404

Confirm that the Dockerfile copies:

```dockerfile
COPY --from=builder --chown=1000:1000 /app/.next/static ./.next/static
```

For public assets, confirm that it also copies:

```dockerfile
COPY --from=builder --chown=1000:1000 /app/public ./public
```

Verify that the requested asset path belongs to the current build.

### Docker build fails

Inspect the complete output:

```bash
docker build --progress=plain -t portfolio-web:port14 .
```

Common causes include:

- Docker daemon unavailable.
- Invalid Dockerfile instructions.
- Dependency installation failures.
- Inconsistent npm lockfile.
- Missing build-context files.
- Next.js compilation or TypeScript errors.
- Missing standalone artifacts.

Fix the underlying cause before rebuilding.

### Docker container exits unexpectedly

Inspect all containers:

```bash
docker ps -a
```

For containers that still exist, inspect their logs:

```bash
docker logs portfolio-web-test
```

If the container was started with `--rm`, it may already have been removed after exiting.

For troubleshooting, rerun it without `--rm` so the stopped container and logs remain available.

### Container runs as the wrong user

Verify the runtime Dockerfile includes:

```dockerfile
USER node
```

Check the runtime identity:

```bash
docker exec portfolio-web-test id
```

Expected UID:

```text
1000
```

### Tests or linting fail

Run the relevant command independently:

```bash
npm run lint
npm test
```

Resolve the underlying issue rather than bypassing validation.

## 11. Repository Responsibilities

| Repository | Responsibility |
|---|---|
| `portfolio-web` | Frontend application |
| `portfolio-api` | Backend APIs and application logic |
| `portfolio-worker` | Background-processing component |
| `portfolio-platform` | Cross-repository orchestration and integration setup |

Each application repository owns its component-specific dependencies, configuration, tests, and executable entry points.

The `portfolio-web` repository owns the Dockerfile used to build and run its Next.js application.

The `portfolio-platform` repository owns the future cross-repository Docker Compose configuration.

This separation keeps application implementation independent of system-level orchestration.

## 12. Development Roadmap

The frontend will evolve incrementally as portfolio functionality is introduced.

Planned capabilities include portfolio-specific pages and components, backend API integration, and appropriate application-level testing.

The immediate integration roadmap includes:

- Containerization of the individual application components.
- Local PostgreSQL configuration.
- Docker Compose orchestration across Web, API, Worker, and PostgreSQL.
- A minimal API health endpoint.
- Web-to-API connectivity validation.
- Reproducible integrated startup and teardown documentation.
- Independent validation of the integrated Story acceptance criteria.

PORT-14 establishes the Web application's standalone container runtime.

It does not introduce business-specific UI, backend connectivity, or production deployment orchestration.

Implementation work, technical decisions, and validation are tracked through GitHub, Jira, and the Portfolio Platform Confluence roadmap.

This README describes the currently supported setup and behavior.
