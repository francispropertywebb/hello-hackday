# PRD: After the Drive (working title)

**Status:** agreed 1 December 2026. Sections 1 to 7 and 9 are decisions; section 8 lists what remains unproven.

## 1. Problem

Parents want to help their child improve, but post-match feedback can be heard as criticism. For example, one parent praised their 11-year-old before giving feedback, and she heard it as overly critical with no praise. This is one family's experience.

## 2. Users and goal

- **User:** a parent of a 9 to 12-year-old footballer who already knows these talks go badly.
- **Goal:** support both improvement and the relationship. **If they conflict, the relationship and enjoyment win.** A feature that helps football but risks the relationship is out.

## 3. Main user journey

The parent uses it alone, later that day, after the drive home.

1. **Check in:** how did the drive go, and how does my child seem now? If they're upset, the app suggests comfort or waiting.
2. **Praise alone:** choose one specific thing the child did, with no advice attached.
3. **Examine the advice:** the parent enters what they want to say. The app asks: Is it kind? Can they control it? Are they ready? Is it the coach's job?
4. **Choose:** let it go, ask a question instead, or wait. The app offers a short, plain prompt for that choice.
5. **Talk, parent to child, with the phone away.** If the drive went badly, the app offers a short apology starter.

## 4. Why it's useful

It helps a parent decide whether to give advice, as well as how to word it. Articles give general tips; this works through one real conversation. A parent should be able to finish in about three minutes.

It cannot make the drive that has just happened less awkward. It can help with the next conversation, repair a drive that went badly, and perhaps change habits over time.

## 5. Smallest useful release

- The five-step journey on a mobile web page, with fixed, hand-written prompts
- Simple flags for phrases that may sound critical, with alternatives the parent can ignore
- No account, and nothing entered leaves the device
- A clear "not for use while driving" message

## 6. Leave out

- Park games, including all the prototype's games
- Player ratings and match stats
- Child accounts
- Sharing
- AI rewriting
- Audio recording
- Notifications (reconsider if A3 fails)
- Saving advice before the drive (reconsider if A2 fails)

## 7. Accessibility

- Target WCAG 2.2 AA
- Plain English, large touch targets, and screen-reader and keyboard support
- Strong contrast, resizable text, reduced motion, and no meaning by colour alone
- Prompts that don't require eye contact or an immediate reply, so quiet, texting or talking side by side are valid options

## 8. Unproven assumptions

| # | Assumption | How we'd check |
|---|---|---|
| A1 | Other families have this problem | Ask 5 parents for their last real example |
| A2 | Parents can hold back in the car without help | Ask what was actually said |
| A3 | Parents will remember to use it later | Count match days used |
| A4 | Praise lands better without advice | Ask children what they heard |
| A5 | Children want to talk about it later at all | Ask children, if they're happy to answer |
| A6 | Fixed prompts are useful enough without AI | Try them on paper early; parents rate each prompt |
| A7 | We can recruit 3 to 5 families with no unmet accessibility needs | Ask when recruiting |

## 9. Testing success

**Test:** 3 to 5 families, with a baseline on one match day and then three match days using it. Parents consent, and children can decline.

- **Child:** "How did that talk feel?" (1 to 5), and "What did your parent say you did well?"
- **Parent:** "Did it change what you said?" and "How did the drive feel?" (1 to 5)

**Promising if** most children rate the talk above baseline and can recall the praise, and most parents use it on at least two of three match days.

**Rethink if** children notice no difference or feel "handled", or the drive itself remains the main problem. That last result would support adding the pre-drive step.

With so few families, this can guide the next step, but it can't prove the idea works.
