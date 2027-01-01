**Author:** Mariam Tarek  
**Group:** 1  
**Date:** January 1, 2027

# Dot Bookstore – Website Overhaul Proposal

## 1. Current Website

The current website is a simple static page with three sections: About, Books, and Notify Me.

The Lighthouse audit showed three main points:
- **Performance (96):** Five long main-thread tasks.
- **Best Practices (96):** Some browser errors appeared in the console.
- **Accessibility (100):** No automated issues, but manual checks are still needed.

## 2. Lighthouse Results

The website was tested on mobile using Lighthouse.

| Category | Score | Finding | Suggested Fix |
|---|---:|---|---|
| Performance | 96 | Five long main-thread tasks | Keep JavaScript simple and optimize images. |
| Accessibility | 100 | Automated checks passed | Keep good contrast, labels, and keyboard support. |
| Best Practices | 96 | Browser errors in console | Check and fix the errors. |
| SEO | 100 | Automated checks passed | Keep a clear title and meta description. |

The screenshot below shows the Lighthouse results from the mobile audit.

![Lighthouse mobile audit scores](images/lighthouse-before.png)

## 3. Goals

1. Keep the mobile Performance score above 90.
2. Maintain Accessibility and SEO scores of at least 95.
3. Make sure all forms are easy to use on mobile and with a keyboard.

## 4. Proposed Pages and Features

- **About:** A static page with information about the bookstore.
- **Book Catalogue:** Shows available books, categories, and prices. It can start as a static page.
- **Notify Me:** Allows visitors to submit their email to receive updates. This needs a backend to save email addresses.

Static pages work well for information that rarely changes, while full-stack features are better when data needs to be saved or updated.

## 5. Tools

- HTML and CSS for the website structure and design.
- JavaScript for interactive features.
- Git and GitHub for version control.
- GitHub Pages for hosting.
- Lighthouse for testing website quality.
- A backend and database for future dynamic features.

## 6. Development Plan

**Phase 1 – Planning**
- Review the current website.
- Identify problems and plan the new design.

**Phase 2 – Development**
- Improve the design.
- Build the About and Catalogue pages.
- Add the Notify Me feature.

**Phase 3 – Testing and Launch**
- Test on mobile and desktop.
- Run Lighthouse again.
- Fix any remaining issues before launch.

## 7. Git Workflow

- Keep `main` stable.
- Create a new branch for each task.
- Commit changes with clear messages.
- Push the branch and open a Pull Request.
- Ask a teammate to review the changes.
- Apply feedback and merge into `main`.

## 8. Risks and Solutions

**Risk 1: The website may become slow as more books are added.**

Solution: Optimize images and avoid unnecessary JavaScript.

**Risk 2: User email addresses may not be handled safely.**

Solution: Use HTTPS, validate form inputs, and protect stored data.

---

# Part A – Questions

## 1. Static vs. Full-Stack Website

A static website is best for content that does not change often, while a full-stack website supports dynamic features and data storage. The About page can be static because it only provides information. The Book Catalogue can start as static but may need a backend if prices and books change often. Notify Me needs a full-stack solution because it must save email addresses.

## 2. Main Lighthouse Issues

The three main issues on the old website are Performance, Accessibility, and Best Practices. Slow loading affects all visitors, especially those with slow internet, so the large hero image should be optimized. Missing alt text and poor contrast make the site harder to use for some visitors, so images need alt text and colors need better contrast. The HTTP issue should also be fixed by using HTTPS to secure the connection.

## 3. Build Order and Git Workflow

First, improve the website structure and fix the main performance and accessibility issues. Second, build the Book Catalogue and Notify Me features. Finally, test the website and fix any remaining problems. Developers should work on separate branches, push their changes, and open Pull Requests for review before merging into `main`.
