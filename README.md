# Glory Strategic Alliance: Company Website

A responsive multi-page website for Glory Strategic Alliance, a PR and communications agency. It presents the agency's services and clients, and has a working contact form. Built with plain HTML, CSS and JavaScript plus a small PHP mail handler, with no frameworks or build step.

<!-- Add a screenshot here, e.g.
![Home page](images/screenshot.png) -->

## Pages

| Page | Contents |
| --- | --- |
| `index.html` | Hero, animated stats, scrolling client logos, the agency's approach and an overview of its services |
| `about.html` | About the agency and its team |
| `services.html` | Six services in detail: PR and reputation management, events, media monitoring, social media, content creation, and brand activations |
| `contact.html` | Contact form and details |

## Features

- **Responsive layout** with a slide-in mobile menu and overlay.
- **Header that changes on scroll,** plus highlighting of the current page's link.
- **Scroll reveal animations** using `IntersectionObserver`.
- **Animated counters** that count up when the stats come into view.
- **Smooth scrolling** for in-page links.
- **Contact form without a page reload:** JavaScript sends the form to `contact.php`, which validates and sanitises the input, emails the message and returns a JSON response that the page displays.

## Tech stack

HTML5 · CSS3 (custom properties, `clamp()` for fluid type) · Vanilla JavaScript · PHP (`mail()`)

## Running it locally

The pages work when opened directly in a browser. The contact form needs PHP:

```bash
php -S localhost:8000
```

Then open http://localhost:8000. To deliver messages, set the recipient address at the top of `contact.php`, and run the site on a server with mail configured (most shared hosting is).

## Project structure

```
index.html  about.html  services.html  contact.html
contact.php     Contact form handler
css/styles.css  All styles
js/main.js      Navigation, animations, counters, form handling
images/         Logo, photography and client logos
```

## Author

**Upeja Perera**, full stack developer, Colombo, Sri Lanka
[GitHub](https://github.com/Upeja) · [LinkedIn](https://www.linkedin.com/in/upeja-perera-7528a7260/)
