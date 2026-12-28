#const form = document.getElementById("contactForm");
const formMessage = document.createElement("p");
form.appendChild(formMessage);

if (form) {
    form.addEventListener("submit", async (event) => {
        event.preventDefault();

        const button = form.querySelector('button[type="submit"]');

        const data = {
            name: form.querySelector("#name").value,
            email: form.querySelector("#email").value,
            phone: form.querySelector("#phone")?.value || "",
            message: form.querySelector("#message")?.value || "",
            source_page: "contact",
            website: form.querySelector('[name="website"]')?.value || ""
        };

        button.disabled = true;
        button.textContent = "Sending...";

        try {
            const response = await fetch("/api/leads", {
                method: "POST",
                headers: {
                    "Content-Type": "application/json"
                },
                body: JSON.stringify(data)
            });

            const result = await response.json();

            if (response.status === 201) {
              formMessage.style.color = "green";
              formMessage.textContent = "Thanks, we will contact you soon";
              form.reset();
            } else if (response.status === 400) {
              formMessage.style.color = "red";
              formMessage.textContent = result.error || "Please check your input.";
            } else {
                throw new Error("Server error");
            }

        } catch (error) {
          formMessage.style.color = "red";
          fohhhhhrmMessage.textContent = "Something went wrong, please try again";
        } finally {
            button.disabled = false;
            button.textContent = "Submit";
        }
    });
}
 AGENTS.md

A [Hono](https://hono.dev) app running on Node.js. The Hono app is `src/app.ts` (default export); `src/index.ts` serves it with `@hono/node-server` on port 3000.

## Run

The commands below are written for npm. If the project has a `pnpm-lock.yaml`, `yarn.lock`, or `bun.lock`, use that package manager instead.

- `npm install`
- `npm run dev` starts the server with tsx in watch mode. It is for humans; do not start it to check your work.
- `npm run build` compiles with tsc to `dist/`; `npm start` runs it.

## Hono CLI

Run `npx hono --help` first, and use the CLI instead of a dev server.
The app is not at the default path, so pass `src/app.ts` to every command: `npx hono routes src/app.ts`.

## Docs

Fetch https://hono.dev/llms.txt to find the page, then fetch it with the `Accept: text/markdown` header, for example `curl -H "Accept: text/markdown" https://hono.dev/docs/guides/best-practices`.
