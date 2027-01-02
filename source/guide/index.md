Cookie consent for websites that respects the visitor's answer:

- **Accept All** and **manual choices** are kept for good.
- **Deny** lasts only for the current visit: the visitor is asked again on the next one.
- **Required** categories are always on.
- **Raising the version** asks everyone again after the categories change.
- **`hasConsent(…, "analytics")`** tells your code whether it may load a tool.
- **`openConsent()`** reopens the panel from a "Cookie Preferences" link.
- **Only required cookies?** The panel just tells: one button (`acknowledge`, such as "Got It", kept for good) and the details (`details`) listing what each category is for. There is nothing to deny.

The panel comes ready made, with Accept All, Deny, Customize, switches and Save Choices. It is animated and styled entirely with CSS variables, and its text comes from props in any language.

## Use

```ts
export const CONSENT = {
  storageKey: "consent",
  version: 1,
  categories: [{ key: "required", required: true }, { key: "analytics" }],
};
```

```tsx
<ConsentPanel configuration={CONSENT} copy={COPY[locale]} className={styles.panel} icon={<CookieIcon />} />
```

```css
.panel {
  --consent-background: var(--background);
  --consent-foreground: var(--foreground);
  --consent-radius: 4px;
  left: 16px;
}
```

```ts
if (hasConsent(CONSENT, "analytics")) loadAnalytics();
addEventListener(CONSENT_CHANGE_EVENT, () => {
  /* the answer changed */
});
```
