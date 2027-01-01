---
description: "How an agent designs websites, desktop, mobile and other apps with Ferro Designer: source, design system, build, look, fix, record, push."
mode: on-demand
priority: 69
---

# Design With Ferro Designer

Follow these steps when you design or redesign a website, a desktop app, a mobile app or any other surface for a Ferro product. Drive Ferro Designer through its MCP tools. Use Ferro Desktop to see the real window. Write page and app code with your own file tools.

## Steps for every surface

1. **Read the source.** Call `repo_brief` on each repository. Write copy only from its statements, and keep the file and line of each claim. Never invent a number, quote, customer or feature. Label sample data as a sample.
2. **Look up what is known.** Call `knowledge_search` for the surface before you choose a direction.
3. **Start from the design system.** Call `brand_get` and `ds_get`. Every color, font, space and duration comes from a token. If a value is missing, change the system first, then use it.
4. **Choose one idea from the product.** Take it from a mechanism only this product has. Call `trial_suggest` for combinations that were not tried yet. A new site must not repeat the subject, layout or main technique of the last one.
5. **Build the first screen, then look at it.** Continue only when it works.
6. **Look after every change.** Use `app_capture` and `app_interact`. Move with `studio_navigate`, and check the real window with Ferro Desktop. Never judge a design from its code, or a tool from its success message.
7. **Fix what the pictures show,** and repeat until nothing in the checks below fails.
8. **Record what you learned** with `knowledge_save`: what worked, what failed and why. Record the combination as good, neutral or bad with `trial_save`. Improve Ferro Designer itself when a tool was missing or misled you.
9. **Push the final revision** to the product's own repository, in `site/` on a `feat/website` branch for a website. Ask before you merge, publish or deploy.

## Checks before it is done

| Check | Pass |
| :--- | :--- |
| Sizes | Right at 1920, 1440, 1024, 820 and 390 pixels, from top to bottom |
| Motion | Right at every step of the scroll, and complete with reduced motion |
| Fallback | A real picture stands in when 3D or an image cannot load |
| Controls | Each one tried with pointer and keyboard, including refusal and empty states |
| Reading | `app_accessibility` lists no AA or AAA issues at each size, and in each state (`each` tries every choice). Text never crosses a busy picture |
| Content | The four parts below are complete |
| Health | `app_diagnostics` shows no problems and close to 60 frames a second |
| Truth | Every claim still matches its source |

## What every product site contains

- **Installation:** one line to copy for each system. Run every line in an empty home folder first. Say what it needs, and say which systems were not tested.
- **Screenshots:** real ones, from an empty profile. Check each picture for names, paths and private files.
- **Documentation:** a page for each thing the product does, each command, each setting and each error, with search.
- **Hero pictures:** a wide and an upright version, with one effect that fits the product. Use pictures at more than one size on the page.

## What changes by surface

- **Web:** one strong first screen, one main action, and a control that lets the visitor try a real rule of the product.
- **Desktop:** use the platform's menus, keys, windows and scrolling. At most two bars above the work. Put the brand in color, type and one signature element.
- **Mobile:** one task on each screen, touch targets of at least 44 points, and safe areas kept clear. Design for the thumb, then check small and large phones.
- **Other apps (terminal, menu bar, widgets):** use the smallest set of elements that still shows state. Apply the same words and colors.

## Pictures

- Generate pictures with `forge_image_generate`. Make one master, then make each later state from it with `forge_asset_refine` so that they line up.
- Product pages use the crew from the branding rule.
- Open every picture before you use it. Results that run at the same time can return in another order.
- Never generate text, logos, screenshots or people presented as real.
