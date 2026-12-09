# Focus Bear UX Review

## 1. Purpose and Testing Approach

This review records my experience exploring the Focus Bear application from the perspective of a new user. I focused on discovering the main features, navigating the application, reviewing settings and customisation options, and identifying confusing or unclear areas.

Overall, I found the main features easy to locate, and the settings and customisation options were intuitive. I did not find the general navigation difficult. The main issues I identified relate to dark-mode consistency and how easily users can access the dark-mode control.

The observations below distinguish confirmed issues from usability suggestions and positive observations. Not every point is a bug.

## 2. UX Observations

### Observation 1 — Dark-mode inconsistency across the interface

**Type:** UI bug / visual consistency

**Description:**

I noticed that dark mode is not applied consistently throughout the application. Some parts of the interface do not match the selected dark theme, creating an inconsistent appearance.

**Why this matters:**

Users who choose dark mode expect the interface to follow that setting consistently. Inconsistent colours can make parts of the application feel disconnected and can affect readability and the overall experience.

**Suggested improvement:**

Review the application screens and shared UI components to ensure that all relevant backgrounds, text, borders, cards, menus and controls use the correct dark-mode theme tokens. Test the main screens and settings after switching between light and dark modes.

**Evidence:**

I previously captured screenshots showing the dark-mode inconsistency. Add those screenshots to the repository alongside this review if they are available.

### Observation 2 — Dark mode is not easy to toggle

**Type:** UX improvement

**Description:**

There is no dedicated, easily accessible dark-mode toggle on the main screen or sidebar. Users need to navigate to **Settings → UI → Dark Mode** to switch between light and dark mode.

**Why this matters:**

Users may want to change the theme depending on their environment, lighting or personal preference. Having to navigate through several settings steps makes this adjustment less convenient and makes the option less discoverable.

**Suggested improvement:**

Consider adding a dedicated theme toggle in a convenient location, such as the top-right area of the application or the sidebar. The existing setting can remain available for users who want more detailed display preferences.

### Observation 3 — Focus-session timer labels could be clearer

**Type:** Minor UX clarity suggestion

**Description:**

On the focus-session screen, several time indicators appear at the same time. In my screenshot, the main timer shows **8 min 39 sec**, the sidebar shows **Focusing (9m left)**, and the progress indicator says **11 min of 20 min**.

These values appear consistent: the session has run for approximately 11 minutes and has about 9 minutes remaining. However, the progress label does not explicitly say whether it represents elapsed time or remaining time.

**Why this matters:**

A new user may need to work out what each time indicator represents. Clear labels can make the session status easier to understand at a glance.

**Suggested improvement:**

Use explicit labels such as **Time remaining** for the countdown and **Elapsed time: 11 min / 20 min** for the progress indicator. This would make the relationship between the timers immediately clear.

**Evidence:**

`focus_bear_ux_evidence/focus-session-main-screen.webp`

### Observation 4 — Main navigation is easy to discover

**Type:** Positive usability observation

**Description:**

I found the main features easy to locate using the sidebar. The navigation is separated into clear groups such as **Main**, **Tools** and **Preferences**. Items such as Day Plan, Focusing, Todo List, Notes, Focus Music, Stats, Blocking and Settings are labelled clearly.

**Why this works well:**

Grouping related features makes the application easier to explore. Clear labels also help new users understand where to find the functionality they need.

**Recommendation:**

Keep the existing grouping and clear labels. Continue to use consistent naming and placement when adding new features.

### Observation 5 — Settings and customisation options are intuitive

**Type:** Positive usability observation

**Description:**

I found the settings and customisation options intuitive to navigate. The available options were reasonably easy to locate, and I did not experience major confusion when exploring them.

**Why this works well:**

Discoverable settings help users adapt the application to their preferences without needing to spend too much time searching.

**Recommendation:**

Maintain the current organisation of settings and keep related preferences grouped together. A more accessible theme toggle could complement the existing settings rather than replacing them.

### Observation 6 — The focus-session screen presents useful controls and task information

**Type:** Positive usability observation

**Description:**

The focus-session screen brings the main session controls together. It shows the ongoing session timer, the blocking progress indicator, options to subtract or add five minutes, a pause control and an option to end the session.

The **Active Task** and **Task Queue** panels also make it possible to see whether a task has been assigned to the current session and whether additional tasks are queued.

**Why this works well:**

Keeping session controls and task information visible in one place helps users monitor their focus session without navigating to several different screens.

**Recommendation:**

Keep these controls easy to access and consider the timer-label clarification described in Observation 3.

## 3. Overall Onboarding and Usability Experience

My overall experience exploring Focus Bear was positive.

- The main features were easy to find.
- The sidebar navigation was organised into understandable sections.
- Settings and customisation options were intuitive.
- The focus-session screen presented its main controls and task information together.
- The main improvement areas I identified were dark-mode consistency and making the theme toggle easier to access.

I did not find the general navigation or settings experience confusing. The issues and suggestions in this review are therefore focused on the specific areas described above rather than treating every feature as a problem.

## 4. Recommended Improvements

In priority order, I would suggest:

1. **Fix dark-mode inconsistencies.** Ensure that all relevant screens and components respect the selected theme.
2. **Make the theme toggle easier to access.** Add a convenient light/dark mode control while retaining the setting under Settings.
3. **Clarify focus-session time indicators.** Label elapsed time and remaining time explicitly.
4. **Maintain clear sidebar navigation.** Preserve the existing grouping and descriptive feature labels.
5. **Keep settings and focus controls discoverable.** Retain the intuitive settings structure and the visible focus-session controls.

## 5. Screenshot Evidence

The following screenshot shows the focus-session screen, including the sidebar navigation, session timer, progress indicator, focus controls, Active Task panel and Task Queue panel.

![Focus Bear focus-session main screen](focus_bear_ux_evidence/focus-session-main-screen.webp)

Previously captured screenshots of the dark-mode inconsistency can also be added to the repository as supporting evidence for Observation 1.

## 6. Bug Reporting

The onboarding task asks interns to report bugs and improvement ideas using the bug reporting form in `team.focusbear.io`, under **Help & Support → Bug Reporting**.

The dark-mode inconsistency should be submitted as a bug report. The missing quick-access dark-mode toggle and timer-label clarification can be submitted as UX improvement suggestions, rather than being described as confirmed bugs.

After submitting each report, record its title or reference in the relevant issue comment if appropriate.

## 7. Completion Checklist

- [x] Explored the application and reviewed the main navigation.
- [x] Reviewed settings and customisation options.
- [x] Recorded more than five UX observations, including issues, suggestions and positive findings.
- [x] Captured a screenshot of the focus-session screen.
- [ ] Add the previously captured dark-mode screenshots to the repository.
- [ ] Submit the dark-mode inconsistency through the bug reporting form.
- [ ] Submit relevant UX improvement suggestions through the bug reporting form.

*This review records my observations while exploring the application. The timer-label item is a clarity suggestion, not a confirmed functional bug. Positive usability observations are included separately from issues and improvement requests.*
