# WordPress Interview Prep Guide

## 🔥 Quick Review — Top 15 Questions

1. **What happens during the WordPress load sequence?**  
   WordPress loads configuration, sets constants, connects to the DB, loads plugins, the theme, and executes the main query.

2. **What are WordPress hooks?**  
   Hooks are actions and filters that allow custom functions to modify or extend WordPress core functionality.

3. **Difference between actions and filters?**  
   Actions execute custom code; filters modify data before output.

4. **What is `WP_Query` and how is it different from `query_posts()`?**  
   `WP_Query` creates custom queries safely; `query_posts()` modifies the main query directly (not recommended).

5. **How does the REST API work in WordPress?**  
   Routes are registered via `register_rest_route()`. Each route has a callback to handle requests and responses.

6. **What is a nonce in WordPress and why is it used?**  
   Nonces protect URLs and forms from CSRF attacks, ensuring requests come from valid sources.

7. **What are transients in WordPress?**  
   Temporary cached data stored in the DB with an expiration time, useful for performance improvements.

8. **How do you optimize WordPress performance?**  
   Use caching (object, page, transient), lazy loading, optimized queries, a CDN, and reduce autoloaded options.

9. **Explain the difference between `get_option()` and `get_theme_mod()`.**  
   `get_option()` retrieves global settings, while `get_theme_mod()` fetches Theme Customizer settings.

10. **How do you enqueue scripts and styles properly?**  
    Use `wp_enqueue_script()` and `wp_enqueue_style()` hooked into `wp_enqueue_scripts` or `admin_enqueue_scripts`.

11. **How do you secure a WordPress plugin?**  
    Sanitize input, escape output, validate user permissions, use nonces, and follow WPCS.

12. **Explain WooCommerce template overrides.**  
    Copy templates from `plugins/woocommerce/templates/` to `yourtheme/woocommerce/` and customize.

13. **How do you handle large product catalogs in WooCommerce?**  
    Use indexing, caching, optimized queries, and offload reporting to background processes.

14. **What are custom REST API endpoints used for?**  
    For exposing or managing custom data via structured endpoints, especially for integrations.

15. **How do you debug WordPress?**  
    Enable `WP_DEBUG`, use Query Monitor or logs, and test with `error_log()` or WP-CLI tools.

---

## ⚙️ WordPress Core & Architecture

- **Autoloading**: Use Composer’s PSR‑4 autoloading for structured plugin development.  
- **WP Cron**: Simulates scheduled tasks by triggering on page loads.  
- **Hooks Priority**: Lower numbers execute earlier; default is `10`.  
- **Shortcodes**: Add content snippets via `add_shortcode()`.  
- **Options API**: Store site‑wide settings using `add_option()` / `get_option()`.  
- **Custom Post Types**: Define via `register_post_type()` for extending content structure.

---

## 🛒 WooCommerce Development

- Extend checkout fields: use `woocommerce_checkout_fields` filter.  
- Custom endpoints: add via `add_rewrite_endpoint()`.  
- Product data tabs: modify with `woocommerce_product_tabs`.  
- AJAX add‑to‑cart: use `wp_ajax_` and `wp_ajax_nopriv_` hooks.  
- Order meta handling: hook into `woocommerce_checkout_update_order_meta`.  
- Performance: cache product queries, optimize stock syncs.

---

## 🔗 APIs & Integrations

- REST API auth: basic auth, OAuth, or JWT authentication.  
- Webhook handling: validate signatures before processing.  
- External API calls: use `wp_remote_get()` or `wp_remote_post()`.  
- Caching API responses: store transient data to reduce load.

---

## ⚡ Performance & Optimization

- Database: index frequently queried columns.  
- Assets: combine/minify scripts, defer non‑critical JS.  
- Media: use WebP and lazy loading.  
- Object caching: implement Redis or Memcached.

---

## 🧠 PHP, JS, and Tools

- Composer for dependency management.  
- ESLint/WPCS to ensure code consistency.  
- React (common in modern WP admin UI and Gutenberg blocks).  
- WP‑CLI to automate maintenance and deployment.

---

## 💬 Mock Interview — Quick Practice

1. Explain the template hierarchy in WordPress.  
   Determines which template file loads for a given request (e.g., `single.php`, `archive.php`).

2. How would you improve slow REST API responses?  
   Cache responses, optimize SQL, and use object caching.

3. What’s the role of capabilities in WP?  
   Define user permissions and roles for access control.

4. Describe a challenge in plugin dev and your solution.  
   Example: improved performance via transients and async queues.

5. How would you debug fatal errors?  
   Use `WP_DEBUG_LOG`, error logs, and plugin isolation testing.

---

✅ Tip: Review WordPress VIP coding standards and WPCS rules for senior‑level interviews.
