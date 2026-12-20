# Form: before / after

## ❌ Before
```html
<input placeholder="Email" />
<input placeholder="Phone" />
<button>Submit</button>
<!-- error: red border, no words; form clears; double-click = double send -->
```

## ✅ After
```html
<form novalidate>
  <div>
    <label for="email">Email</label>
    <input id="email" name="email" type="email" autocomplete="email"
           aria-describedby="email-help email-error" />
    <p id="email-help">We'll send your receipt here.</p>
    <p id="email-error" role="alert"><!-- "That email looks incomplete — check for an @ sign." --></p>
  </div>
  <div>
    <label for="phone">WhatsApp number</label>
    <input id="phone" name="phone" type="tel" autocomplete="tel" inputmode="tel" />
  </div>
  <button type="submit">Send order</button>
  <!-- while sending: disabled + label "Sending…" -->
</form>
```
Plus: values kept on error, focus moves to first error, success says what happened and what happens next.
