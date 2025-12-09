---
title: Callout
description: Callouts are used to display important messages inline.
layout: component
category: Feedback & Status
---

```html {.example}
<wa-callout>
  <wa-mpc-icon slot="icon" name="circle-info" variant="regular"></wa-mpc-icon>
  This is a standard callout. You can customize its content and even the icon.
</wa-callout>
```

## Examples

### Variants

Set the `variant` attribute to change the callout's variant.

```html {.example}
<wa-callout variant="brand">
  <wa-mpc-icon slot="icon" name="circle-info" variant="regular"></wa-mpc-icon>
  <strong>This is super informative</strong><br />
  You can tell by how pretty the callout is.
</wa-callout>

<br />

<wa-callout variant="success">
  <wa-mpc-icon slot="icon" name="circle-check" variant="regular"></wa-mpc-icon>
  <strong>Your changes have been saved</strong><br />
  You can safely exit the app now.
</wa-callout>

<br />

<wa-callout variant="neutral">
  <wa-mpc-icon slot="icon" name="gear" variant="regular"></wa-mpc-icon>
  <strong>Your settings have been updated</strong><br />
  Settings will take effect on next login.
</wa-callout>

<br />

<wa-callout variant="warning">
  <wa-mpc-icon slot="icon" name="triangle-exclamation" variant="regular"></wa-mpc-icon>
  <strong>Your session has ended</strong><br />
  Please login again to continue.
</wa-callout>

<br />

<wa-callout variant="danger">
  <wa-mpc-icon slot="icon" name="circle-exclamation" variant="regular"></wa-mpc-icon>
  <strong>Your account has been deleted</strong><br />
  We're very sorry to see you go!
</wa-callout>
```

### Appearance

Use the `appearance` attribute to change the callout's visual appearance (the default is `filled-outlined`).

```html {.example}
<wa-callout variant="brand" appearance="accent">
  <wa-mpc-icon slot="icon" name="square-check"></wa-mpc-icon>
  This <strong>accent</strong> callout draws attention
</wa-callout>

<br />

<wa-callout variant="brand" appearance="filled-outlined">
  <wa-mpc-icon slot="icon" name="fill-drip" variant="regular"></wa-mpc-icon>
  This callout is both <strong>filled</strong> and <strong>outlined</strong>
</wa-callout>

<br />

<wa-callout variant="brand" appearance="filled">
  <wa-mpc-icon slot="icon" name="fill" variant="regular"></wa-mpc-icon>
  This callout is only <strong>filled</strong>
</wa-callout>

<br />

<wa-callout variant="brand" appearance="outlined">
  <wa-mpc-icon slot="icon" name="lines-leaning" variant="regular"></wa-mpc-icon>
  Here's an <strong>outlined</strong> callout
</wa-callout>

<br />

<wa-callout variant="brand" appearance="plain">
  <wa-mpc-icon slot="icon" name="font" variant="regular"></wa-mpc-icon>
  No bells and whistles on this <strong>plain</strong> callout
</wa-callout>
```

### Sizes

Use the `size` attribute to change a callout's size.

```html {.example}
<wa-callout size="large">
  <wa-mpc-icon slot="icon" name="circle-info" variant="regular"></wa-mpc-icon>
  This is meant to be very emphasized.
</wa-callout>

<br />

<wa-callout size="medium">
  <wa-mpc-icon slot="icon" name="circle-info" variant="regular"></wa-mpc-icon>
  Normal-sized callout.
</wa-callout>

<br />

<wa-callout size="small">
  <wa-mpc-icon slot="icon" name="circle-info" variant="regular"></wa-mpc-icon>
  Just a small tip!
</wa-callout>
```

### Without Icons

Icons are optional. Simply omit the `icon` slot if you don't want them.

```html {.example}
<wa-callout variant="brand"> Nothing fancy here, just a simple callout. </wa-callout>
```

### Styling

You can customize the callout's appearance mostly by setting regular CSS properties. `background`, `border`, `border-radius`, `color`, `padding`, `margin`, etc. work as expected.
