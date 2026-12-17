---
name: soft-ui-motion
description: Add or refine subtle UI animations in websites and apps. Use when the user asks for smoother transitions, animated tabs, page or panel reveals, playful opening effects, hover or press feedback, or a motion polish pass.
---

# Soft UI Motion

Start with the interaction that feels abrupt. Identify what stays in place, what changes, and where the user's attention should land. Keep the existing typography, color palette, layout, and navigation behavior. Reuse the project's motion tokens and animation library when available. Plain CSS is usually enough.

## Choose a pattern

Use the smallest combination that explains the change. Treat these values as starting points.

| What the user sees | Professional term | Starting point |
| --- | --- | --- |
| A line slides from Received to Sent | Animated active indicator | Move one persistent underline to the active tab over 320 ms. Measure unequal tabs and update on resize. |
| Content appears as it moves into place | Fade-and-slide transition | Fade in from 8 px away over 280 ms. Reverse direction for Back. |
| An envelope gently rotates into place | Rotational entrance animation | Settle from 6 degrees off the resting angle over 440 ms. Play once on entry. |
| A sealed letter unfolds when opened | 3D perspective transform | Hinge the flap at its top edge with 700 px perspective and rotateX from 0 to −170 degrees over 440 ms. Reveal the paper underneath. |
| An icon nudges on hover | Hover microinteractions | Move an arrow 3 px toward its destination over 180 ms on hover-capable devices. |
| A button compresses under a finger | Press feedback | Scale to 0.98 over 90 ms and return over 160 ms on release or cancellation. |
| Background colors shift smoothly | Color interpolation | Transition background, text, and border colors together over 200 ms. Check contrast throughout. |
| Movement starts quickly and settles gently | Custom ease-out easing | Use `cubic-bezier(.2,.8,.2,1)` for entrances and settling. Use ease-in for short exits. |

## Implement and check

1. Keep controls stable. Update selection, focus, and accessibility state immediately. Animate the indicator and changing content independently. Avoid replaying entrances on ordinary re-renders.
2. Give one focal element the expressive motion. For example, unfold a newly opened letter once, then use a short fade for revisits. Keep quiet themes restrained.
3. Prefer transform and opacity for movement. Transition only named properties. Keep hit areas stable, interrupt stale animations on rapid input, and never delay a request to finish an effect.
4. Respect reduced motion. Remove travel, rotation, perspective, and scaling. Show the final state immediately or use a brief opacity change. Preserve visible focus and selected states without relying on movement.
5. Test forward and back, rapid switching, keyboard navigation, touch, and reduced motion where available. Check for clipping, layout jumps, stale content, and focus loss. Say which checks actually ran.
