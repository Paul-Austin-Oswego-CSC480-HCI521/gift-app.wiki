# Test Hooks (data-testid) Convention

Use selectors that reflect how a person uses the page. Prefer an accessible role or label when its
name is stable; use `data-testid` as the fallback when it is not.

## When and how to add a test id

Use hooks for repeated items, state regions such as error banners or empty states, modal hosts and
actions, icon-only buttons, fragile Carbon input names, and each page's `<main>`. Don't add a hook to
every element when a role or label already works.

Name hooks `<page-or-component>-<element>-<type>` in kebab-case:

```html
data-testid="login-submit-button"
```

For repeated items, use the item's data id rather than its position when an id exists:
`wishlist-row-${id}`. Use the position only when the data has no id.

**Naming is an API.** Tell QA before renaming or removing a hook so their tests can be updated.

## Carbon inputs

A hook on a `cds-*` input identifies the custom-element host; the native input is inside its open
shadow root. Use `.locator('input')` when filling it:

```js
await page.getByTestId("login-email-input").locator("input").fill("test@example.com");
```

For the full selector rules and examples, see the repository's
[Carbon conventions: Test hooks](https://github.com/Paul-Austin-Oswego-CSC480-HCI521/gift-app/blob/feature/60-playwright-readiness/frontend/docs/carbon-conventions.md#test-hooks-data-testid).
See also [E2E Testing with Playwright](E2E-Testing-with-Playwright).
