# CyberWords — Design Notes

## 1. Target Audience

CyberWords is intended for senior high school students and everyday internet users who have basic digital skills but may not understand common cybersecurity terms. The content uses short explanations, familiar comparisons, and everyday examples so that readers can learn without needing an advanced IT background. The layout is designed to be viewed on phones, tablets, and desktop computers.

## 2. Persuasive Goal and Elements

The main goal is to encourage visitors to practice safer online habits and become more aware of common cyber threats. The website supports this goal through:

- **Clear explanations:** Simple definitions make cybersecurity topics less intimidating.
- **Practical reminders:** The account-security and online-scams pages encourage safer choices, such as protecting passwords and checking suspicious messages.
- **Real-life examples:** Familiar situations help visitors understand why the terms matter.
- **Trusted resources:** The About & Resources page links to recognized cybersecurity and privacy organizations so visitors can continue learning.

The website informs and encourages safer behavior; it does not promise complete protection from cyber threats.

## 3. Four POUR Accessibility Findings

These are design observations based on reviewing the website's HTML and CSS. They are not a formal accessibility certification or a complete assistive-technology test.

### Perceivable
The five SVG illustrations include descriptive alternative text so visitors using screen readers can understand their purpose. The site also uses a light page background, dark text, and contrasting blue sections to separate content. A further improvement would be to test every text/background color combination with a contrast checker.

### Operable
A visible-on-focus “Skip to main content” link is provided on each page, and navigation links can be reached using a keyboard. Focus styling is added to links, buttons, and inputs so the active control is easier to identify. A full keyboard-only test should still be performed before final submission.

### Understandable
The same navigation labels and general page structure are used throughout the site. Headings describe the topic of each section, and definitions use straightforward language. This helps visitors predict where information is located and understand the content.

### Robust
The pages use standard HTML elements such as headings, paragraphs, links, lists, tables, and image alternative text. The pages also include character encoding and viewport metadata. These practices help browsers and assistive technologies interpret the content, although testing with different browsers and screen readers is still recommended.

## 4. Two Design Trade-offs

1. **Simple wording versus technical detail:** The definitions are intentionally short and easy to understand. This makes the site more approachable for beginners, but some advanced technical details are left out. Visitors are directed to trusted external resources for deeper information.
2. **Consistent navigation versus available screen space:** Reusing the same navigation on every page makes the site predictable. On smaller screens, however, the navigation takes up more vertical space. The CSS changes the header and content layout at narrower screen widths to make the pages easier to use.

## 5. Ethical Consideration

CyberWords is an educational project. It avoids presenting itself as a professional security service and reminds visitors that its content does not replace expert advice or incident response. The website encourages users to verify suspicious messages through official channels instead of clicking unknown links. External materials remain credited to their respective owners, and the original SVG illustrations are identified as project-created artwork with AI assistance used to generate the SVG code.

## 6. Credits

### Information and accessibility references
- Cybersecurity and Infrastructure Security Agency (CISA) — [Secure Our World](https://www.cisa.gov/secure-our-world)
- National Institute of Standards and Technology (NIST) — [Computer Security Resource Center Glossary](https://csrc.nist.gov/glossary)
- Federal Trade Commission (FTC) — [How to Recognize and Avoid Phishing Scams](https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams)
- Federal Trade Commission (FTC) — [How to Avoid a Scam](https://consumer.ftc.gov/articles/how-avoid-scam)
- World Wide Web Consortium (W3C) — [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
- WebAIM — [Contrast Checker](https://webaim.org/resources/contrastchecker/)

### Media
- Five cybersecurity SVG illustrations: original illustrations made for the CyberWords project. ChatGPT was used to assist in generating the SVG code.
- Embedded awareness video: Cybersecurity and Infrastructure Security Agency (CISA), [Cybersecurity Awareness Month 2026 Kickoff](https://www.youtube.com/watch?v=2BnIUyXbxYo).

The explanations on this website are simplified in the student's own words for educational use. External resources and media are credited to their respective owners.
