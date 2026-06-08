# Contribution [#]:  Add "Sorting Algorithm Visualizer" Project

**Contribution Number:** 1 
**Student:** Nishalini Shanmugan 
**Issue:** https://github.com/cu-sanjay/Web-Dev-Projects/issues/290  
**Status:** Phase II Complete

---

## Why I Chose This Issue

After comparing 3 issues I found, I have selected the Sorting Algorithm Visualizer Project. It is a clear and beginner-friendly feature request that still gives me meaningful frontend development experience. The repository already has many games and UI components, but the issue points out that it lacks interactive educational tools focused on fundamental computer science concepts. This project helps fill that gap by adding a visual tool that teaches how sorting algorithms work step by step. This issue also matches my current learning goals because it uses vanilla HTML, CSS, and JavaScript instead of a large framework. The proposed project will require me to practice DOM manipulation, asynchronous JavaScript with `async/await` and Promises, UI design, responsive styling, and basic algorithm implementation. I also like that the final result will be easy to demo because users will be able to generate bars and watch Bubble Sort and Selection Sort animate directly in the browser. The issue has clear acceptance criteria: randomized bars, real-time animation, Bubble Sort, Selection Sort, color-coded visual states, a responsive dark-themed UI, and zero external dependencies. The scope of the task is small and realisitic because it only adding a feature to an exisiting project.  


- Check 1: The repository is missing a Sorting Algorithm Visualizer that lets users see how sorting algorithms move through an array step by step. There should be a new project under the `Projects/` directory where users can generate a random set of bars and run Bubble Sort or Selection Sort while watching the bars change color and move into sorted order.
- Check 2: The expected project features are: Generate a randomized array of bars, Animate sorting in real time, Implement Bubble Sort, Implement Selection Sort, Use colors to show comparing, scanning, and sorted states, Build the project with vanilla HTML, CSS, and JavaScript, and Avoid external dependencies or build tools.
- Check 3: This issue matches my skills and learning goals because it uses HTML, CSS, and JavaScript. I can realistically build this with help from documentation and Claude.
- Check 4: It was opened on June 7, 2026, has good first issue and testing labels, no assignee, and no branches or pull requests listed
- Check 5: The issue has helpful context because it explains both the motivation and the proposed solution. It explains that beginners often struggle to understand sorting algorithms by only reading code, and that a visual step-by-step tool would make the concept easier to understand.
- Check 6: The project has clear setup and contribution documentation. The repository is designed for static HTML, CSS, and JavaScript projects, so I do not need to install dependencies or run a build system. The contribution process expects projects to be placed inside the `Projects/` directory with their own files.

---

## Other Issues that were considered

**Issue:** Add tests for cwd_to_slug() edge cases and Windows paths #2
**Issue Link:** https://github.com/senapati484/claude-recall/issues/2

- Check 1: This issue is missing automated tests for edge cases like Windows paths, WSL paths, spaces, and so on. The main fix would be addding pytest tests for these cases. 
- Check 2: Add pytest, create tests/test_utils.py, and write unit tests for one function
- Check 3: Python Testing matches my background and I can use Claude to help with my understanding 
- Check 4: It was opened on June 3, 2026, has good first issue and testing labels, no assignee, and no branches or pull requests listed
- Check 5: The issue gives suggested inputs and expected outputs, plus exactly where to implement tests.
- Check 6: The README has install requirements and project file references. The README mentions requirements like Python 3.8+, Claude Code, and Obsidian.

**Issue:** Add Copy Success Notification #5

**Issue Link:** https://github.com/javvajishalini/GitMaster/issues/5

- Check 1: The app already has copy buttons for Git commands, but users need visual feedback after copying. The task would be a success message appears after copying and disappears automatically.
- Check 2: Add a notification/toast behavior for copy buttons, which is some frontend work. 
- Check 3: This is React/JavaScript frontend work, which I have a bit of in WEB101
- Check 4: The issue was opened on June 3, 2026, has no assignee, and shows no branches or pull requests already solving it.
- Check 5: The issue gives clear requirements: show success notification, auto-dismiss it, keep UI styling consistent, and make it work across all copy buttons.
- Check 6: The repo has a README and CONTRIBUTING.md. The README says the project uses React/Vite/Tailwind and gives setup steps: clone, npm install, npm run dev, then open localhost:5173.

**Issue:** Feature: Add <RippleButton> Component #7

**Issue Link:** https://github.com/Keshav-poha/Cursors/issues/7

- Check 1: The issue asks for a React <RippleButton> that calculates where the user clicked inside the button and spawns an expanding circular div from that exact coordinate.
- Check 2: The issue specifically says to create src/RippleButton.jsx and export it
- Check 3: This is React/JavaScript/CSS work, which I have a bit of in WEB 101
- Check 4: It was opened on June 3, 2026, has good first issue, has no assignee, and shows no branches or pull requests.
- Check 5: The issue gives the feature behavior and file location, but not many implementation hints or examples, which might be an problem. 
- Check 6: The repo has a README, CONTRIBUTING.md, and local setup steps: run npm install, npm run dev, then run the showcase with cd showcase && npm install && npm run dev.

---

## Understanding the Issue

### Problem Description

The repository currently has many games and UI components, but it does not have many interactive educational tools focused on computer science concepts. Specifically, there is no project that visually teaches how sorting algorithms work.

Issue #290 mentions adding a **Sorting Algorithm Visualizer** project under the `Projects/` directory. The visualizer should allow users to generate a random array of bars and watch sorting algorithms run step by step. The requested algorithms are **Bubble Sort** and **Selection Sort**, with color-coded states for comparing, scanning, and sorted elements.


### Expected Behavior

After this issue is fixed, the repository should include a new project folder:

Projects/Sorting Algorithm Visualizer/

The project should allow users to:

1. Open the project directly in a browser.
2. Generate a randomized array of bars.
3. Run Bubble Sort and watch the bars animate step by step.
4. Run Selection Sort and watch the bars animate step by step.
5. See visual color feedback:
    - Red for elements currently being compared.
    - Yellow for elements currently being scanned.
    - Green for elements that are fully sorted.
6. Use the project without external dependencies, build tools, frameworks, or a server.

### Current Behavior

Currently, the repository does not include a Sorting Algorithm Visualizer project under the Projects/ directory. Because the project does not exist yet, users cannot visualize Bubble Sort or Selection Sort from this repository.

This is a missing-feature issue rather than a bug. There is no crash or console error to trigger. The “reproduction” is confirming that the this current feature does not exist yet in the project. 

### Affected Components

The main affected area is the Projects/ directory, because the issue asks for a new standalone project to be added there.

Expected new files:

- Projects/Sorting Algorithm Visualizer/README.md
- Projects/Sorting Algorithm Visualizer/project.json
- Projects/Sorting Algorithm Visualizer/index.html
- Projects/Sorting Algorithm Visualizer/style.css
- Projects/Sorting Algorithm Visualizer/script.js

The projects.json should not be edited because the repository documentation says the project index is generated automatically.

---

## Reproduction Process

### Environment Setup

I set up my local development environment by forking and cloning the repository. Since this repository is a static HTML/CSS/JavaScript project collection, there was no package manager setup required. The contributing guide states that projects should be static HTML, CSS, and JavaScript, with no build step, no server, and no package manager. It also says each project must be able to open by double-clicking index.html.

There were no dependency installation issues because the project does not require npm install, pip install, or a local server. I used VS Code to inspect the repository and browser testing to confirm the static pages could be opened locally.

### Steps to Reproduce

1. Fork, clone and then open the repository locally
2. cd into Web-Dev_projects and checkout the working branch (git checkout -b fix-issue-290)
3. Inspect the Projects/ directory (ls Projects)
4. Run the following commands to confirm that no Sorting Algorithm Visualizer Project Exists
    - Get-ChildItem -Recurse Projects | Select-String -Pattern "sorting"
    - Get-ChildItem -Recurse Projects | Select-String -Pattern "bubble"
    - Get-ChildItem -Recurse Projects | Select-String -Pattern "selection"
    - Get-ChildItem -Recurse Projects | Select-String -Pattern "visualizer"
5. Check where a folder already exists at Projects/Sorting Algorithm Visualizer/
6. Observed result: no existing Sorting Algorithm Visualizer project was found.

### Reproduction Evidence

- **Commit showing reproduction:** https://github.com/nishalinishanmugan/Web-Dev-Projects/commit/ec88890f504d361d16127cf5c5fe4c797154649c 
- **Screenshots/logs:** Not Applicable 
- **My findings:** The requested project does not currently exist in the Projects/ directory. This confirms the issue is still valid and gives me a clear baseline for implementation.

---

## Solution Approach

### Analysis

The root cause is that the repository does not currently include an interactive educational project for visualizing sorting algorithms. There is no broken function or incorrect code path to fix. Instead, the missing functionality is caused by the absence of a project folder and implementation files for the Sorting Algorithm Visualizer.

The issue specifically requests a new project under the Projects/ directory using vanilla HTML, CSS, and JavaScript. The project must align with the repository’s static-only guidelines, meaning I should not use React, p5.js, Canvas libraries, npm packages, or a build system.

### Proposed Solution

I will add a new standalone static project called Sorting Algorithm Visualizer under the Projects/ directory. The project will use native DOM manipulation and CSS transitions to represent array values as vertical bars. Users will be able to generate a new random array and animate either Bubble Sort or Selection Sort.

At a high level, the solution will:

1. Create a responsive browser UI.
2. Generate randomized bar data.
3. Render bars dynamically in the DOM.
4. Animate Bubble Sort using async/await.
5. Animate Selection Sort using async/await.
6. Use color-coded visual states for comparison, scanning, and sorted bars.
7. Disable controls while sorting is running to prevent overlapping animations.
8. Include required project documentation and metadata files.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** The problem is that the repository lacks an interactive educational tool for sorting algorithms. The expected behavior is a new static project that lets users visually understand how Bubble Sort and Selection Sort work by watching bars move and change colors step by step.

**Match:** The repository’s contribution guide says new projects should be added under Projects/, use Title Case folder names with spaces, and include README.md, project.json, and index.html. Additional files such as style.css and script.js are allowed. The guide also says projects must be static HTML/CSS/JavaScript with no build step, no server, and no package manager.

I will follow the same pattern:

Projects/ Sorting Algorithm Visualizer/
 - README.md
 - project.json
 - index.html
 - style.css
 - script.js

**Plan:** [Step-by-step implementation plan]
1. Create the new project folder. Projects/Sorting Algorithm Visualizer/

2. Add index.html.
- This file will contain:
    - Page title.
    - Short project description.
    - Controls section.
    - Generate New Array button.
    - Bubble Sort button.
    - Selection Sort button.
    - Optional speed control.
    - Bar container for rendering the array.

3. Add style.css.
- This file will define:
    - Dark-themed layout.
    - Responsive page styling.
    - Bar container layout.
    - Bar styles.
    - Button styles.
    - Visual states:
        - Normal bars.
        - Comparing bars.
        - Scanning bars.
        - Sorted bars.
    - Mobile-friendly layout.

4. Add script.js.
- This file will implement:
    - Random array generation.
    - Bar rendering.
    - A sleep() helper function for animation delay.
    - A renderBars() or updateBars() function.
    - Bubble Sort animation.
    - Selection Sort animation.
    - Button disabling/enabling during sorting.
    - Final sorted-state coloring.

5. Add project.json.
- This file will include:
    - title: "Sorting Algorithm Visualizer"
    - description: one sentence under 160 characters.
    - author.name: my name.
    - author.github: my GitHub username.
    - tags: relevant tags such as sorting, algorithms, visualizer, and vanilla-js.
    - entry: "index.html".

6. Add README.md.
- This file will describe:
    - What the project does.
    - Features.
    - Technologies used.
    - How to run it.
    - Algorithms included.
    - What I learned.

7. Manually test the project locally.

8. Commit and push changes regularly to the fix-issue-290 branch.

**Implement:** Implementation will happen in Phase III on this branch: https://github.com/nishalinishanmugan/Web-Dev-Projects/tree/fix-issue-290

Current implementation status: Phase II planning complete. Coding will begin in Phase III.

**Review:** Before opening a pull request, I will self-review against the repository’s contribution guidelines.

Self-review checklist:

- Project is inside the Projects/ directory.
- Folder name is Title Case with spaces: Sorting Algorithm Visualizer.
- Required README.md file is present.
- Required project.json file is present.
- Required index.html file is present.
- Project uses only HTML, CSS, and JavaScript.
- No external dependencies are used.
- No build step is required.
- No server is required.
- Project opens directly from index.html.
- I did not manually edit the root projects.json file.
- Code uses const and let instead of var.
- Code is readable and organized.
- UI is responsive.
- Buttons are keyboard accessible.
- There are no console errors during normal use.
- Project works in Chrome.
- Project works in Firefox.

**Evaluate:** Since this is a static frontend project, I will verify the solution manually in the browser.

Manual test plan:

1. Open Projects/Sorting Algorithm Visualizer/index.html
2. Confirm the page loads successfully.
3. Open browser DevTools and confirm there are no console errors.
4. Confirm a random array of bars appears on page load.
5. Click Generate New Array.

Expected result: A new randomized set of bars appears.

6. Click Bubble Sort.

Expected result: The bars animate step by step. Compared bars change color. Sorted bars turn green. The final array is sorted in ascending order.

7. Generate a new array again.

8. Click Selection Sort.

Expected result: The bars animate step by step. The current scan/minimum state is visually shown. Sorted bars turn green. The final array is sorted in ascending order.

9. Try clicking buttons while sorting is running.

Expected result: Buttons are disabled or ignored while sorting is active, so multiple sorting animations do not run at the same time.

10. Resize the browser window.

Expected result:The layout remains usable and responsive.

11. Repeat the main tests in Firefox.

12. Validate project.json.

Expected result: The JSON is valid, the title matches the folder name exactly, and the entry file is index.html.

13. Review README.md.

Expected result: The README explains what the project does and how to run it locally.

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
