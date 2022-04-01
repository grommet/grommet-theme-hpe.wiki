# Migrating from HPE Theme 2.x to 3.x

This migration guide is intended to create a smoother migration from HPE theme ^2.0.0 to HPE theme ^3.0.0. Thank you for using the HPE Design System.

## Breaking Changes

### Breakpoints

- In order to allow for more granular layout support, we have added two NEW breakpoints: `xsmall` and `xlarge`.
- We have also adjusted the ranges of `small`, `medium`, and `large` breakpoints.

See the table below for breakpoints defined by the HPE Design System.

| T-shirt Size   | NEW Range (px)         |  OLD (deprecated) Range |
| -------------- | ----------    | -----------------:
| **xsmall**    | 576 and below |      N/A
| **small**     | 577 - 768     |      768 and below
| **medium**      | 769 - 1080    |      769 - 1536
| **large**     | 1081 - 1439   |      1537 and above
| **xlarge**      | 1440 and above|      N/A


### Required Code Changes to Ensure Backwards Compatibility

The new `xsmall` breakpoint will affect areas of your application that rely on ResponsiveContext's `size` as a way to conditionally render component and layout behaviors.

1. Any uses of `size !== 'small'` should be replaced with `!['xsmall', 'small'].includes(size)`.
1. Any uses of `size === 'small'` should be replaced with `!['xsmall', 'small'].includes(size)`.

These changes can be achieved with a "Find all and replace" approach, but it is recommended that individual instances are visually verified to ensure no regressions are introduced.

### Example of Required Code Changes

```diff
-     {size !== 'small' ?
        <Nav direction="row">
          {items.map(item => (
            <Button label={item.label} key={item.label} />
          }
        </Nav>
      ) : (
        <Menu label="Menu" items={items} />
      )}
```

```diff
+     {!['xsmall', 'small'].includes(size) ? (`
        <Nav direction="row">
          {items.map(item => (
            <Button label={item.label} key={item.label} />
          ))}
        </Nav>
      ) : (
        <Menu label="Menu" items={items} />
      )}
```