---
name: "Bulk Form Automation & Console Injection"
description: "Bulk form population for large data-entry tasks via browser console JavaScript injection. Use when automating 10+ form rows, when subagent UI clicking would be slow or brittle, or when the user needs a JS snippet to fill fields on their own authenticated web session."
---

# Bulk Form Automation & Console Injection

## Overview
When automating large data entry tasks (e.g., 30+ items) on complex web forms, autonomous subagents executing sequential UI interactions (clicking and typing) can be slow and brittle. 

A highly efficient alternative is generating a structured JavaScript payload that users execute directly within their browser's Developer Console. This approach executes locally, inheriting the user's active authentication state and previously solved access checks.

## Framework-Aware Value Setting
Forms built on virtual DOM frameworks (like React) do not always register direct `.value` mutations. Furthermore, attempting to apply an `HTMLInputElement` value setter directly onto an `HTMLSelectElement` triggers an `Illegal invocation` exception.

The following helper function safely traverses the element's prototype chain to locate the native property descriptor, ensuring values are set correctly and synthetic state events are dispatched.

```javascript
const setNativeValue = (el, val) => {
    if (!el) return;
    
    let proto = Object.getPrototypeOf(el);
    let set = Object.getOwnPropertyDescriptor(proto, 'value')?.set;
    
    // Traverse upwards (React often overrides the direct prototype)
    while (!set && proto) {
        proto = Object.getPrototypeOf(proto);
        if (proto) set = Object.getOwnPropertyDescriptor(proto, 'value')?.set;
    }
    
    if (set) {
        set.call(el, val);
    } else {
        el.value = val;
    }

    el.dispatchEvent(new Event('input', { bubbles: true }));
    el.dispatchEvent(new Event('change', { bubbles: true }));
    el.dispatchEvent(new Event('blur', { bubbles: true }));
};
```

## Pattern Execution
1. Compile the source data offline into a standalone JSON array.
2. Request a visual screenshot of an empty target form row from the user.
3. Use the visual layout to map data fields to element indices (e.g., scanning left-to-right, `inputs[0]` maps to Item Name, `selects[2]` maps to Color). Confirm the mapping against any visible field labels before constructing the payload to ensure multi-column layouts don't misalign indices. Raw HTML inspection is unnecessary.
4. Construct a JavaScript payload utilizing the `setNativeValue` helper to iterate through the data array and apply values to the targeted DOM indices.
5. The user executes the script in the Developer Console of their active browser session.

## Troubleshooting
**Lazy Rendering:** If the form renders rows lazily, the payload may need to await a short delay or a user-triggered row-add before injecting subsequent entries.
