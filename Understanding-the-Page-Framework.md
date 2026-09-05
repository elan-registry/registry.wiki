# Understanding the Page Framework

> **Last Updated**: 2026-08-17 | **Applies to**: v2.29.0+ | **UserSpice Version**: 6.x.x

Why pages in this application look the way they do, and what the boilerplate at
the top of every one of them is actually doing.

**The file-by-file initialization sequence lives in the repo**, where a change to
the boot order also changes the documentation:
**→ [PAGE_LOADING_FLOW.md](https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md)**

## The standard page pattern

Every protected page has the same five parts, in this order:

```php
<?php
// 1. Load UserSpice — database, session, $user, settings, globals
require_once '../../users/init.php';

// 2. Prepare the template — header, navigation, container
require_once $abs_us_root . $us_url_root . 'users/includes/template/prep.php';

// 3. Check access — halt if this user may not be here
if (!securePage($php_self)) {
    die();
}

// 4. Page logic
$car = new Car(dbInt(Input::get('id'), 'id'));

?>

<!-- 5. Page content -->

<?php require_once $abs_us_root . $us_url_root . 'users/includes/html_footer.php'; ?>
```

**The order is not stylistic.** Each step depends on the last:

- `init.php` must run first — nothing else has a database, a session, or a
  `$user` object until it has.
- `prep.php` comes **before** the security check, not after. It opens the
  template, so a page that dies on the security check still renders as a proper
  page rather than a blank response.
- `securePage()` comes before any page logic, so an unauthorized request never
  reaches a query.
- The footer closes what `prep.php` opened. Omitting it produces unclosed markup
  that usually manifests as broken layout further down the page.

## What `securePage()` actually decides

`securePage($php_self)` is not simply "is this user logged in." It resolves the
current path against UserSpice's `pages` table and applies whatever permission
that row carries — which may be none.

This is why **public pages call it too**. The car list, car detail, factory
records, statistics and the privacy policy all call `securePage()` and are all
reachable without an account: the call registers the page and looks up its
tier, and their tier is public.

Which tier a page gets is decided by `PagePermissionClassifier`, not by hand:
anything under `app/admin/`, anything with `admin` or `edit` in the path,
`app/owner/contact/`, `app/api/` and `usersc/` are private; most other paths,
including `docs/`, are public.

**A new page is invisible to this system until it is registered.** After adding
one, run `21-Fix-Page-Permissions.php` on test and then production. A page that
is missing from the `pages` table does not fail open or closed predictably —
it fails confusingly.

## Path registration: `z_us_root.php`

The `$path` array tells UserSpice which directories contain securable pages.
Add a directory **only** when it contains files that call `securePage()`.

Pure API endpoints and action handlers that enforce auth inline — `app/api/cars/`,
`app/api/shared/` — are deliberately absent. `app/api/contact/` is the exception:
its files do call `securePage()`, so it is listed.

Getting this wrong is quiet. An unregistered directory does not throw; its pages
just behave as though their permission row does not exist.

## Server globals

Never read `$_SERVER` directly. `usersc/includes/server_globals.php` validates
and exposes `$php_self`, `$is_https`, `$host`, `$method`, `$request_uri`,
`$current_url`, `$current_origin`, `$remote_addr`, `$referer`, `$user_agent`.

The reason is proxying: the site sits behind Cloudflare, so `$_SERVER['HTTPS']`
and the raw host are not reliable indicators of what the client actually
requested. The validated globals account for that; raw `$_SERVER` reads do not.

## Template layering

The active template is `usersc/templates/customizer/` with an `elanregistry`
child theme. Two rules matter:

- `/users/` and most of `usersc/templates/` are **upstream UserSpice** — do not
  edit them. Project-owned exceptions are listed in
  [CLAUDE.md](https://github.com/elan-registry/registry/blob/main/CLAUDE.md).
- To add navigation, edit `file_nav_custom.php`, not `navigation.php`. To add
  footer content, inject from `usersc/includes/footer.php`.

Editing upstream files works right up until the next framework update silently
reverts them.

## Where to go next

| You need | Go to |
| --- | --- |
| The full boot sequence, file by file | [PAGE_LOADING_FLOW.md][plf] |
| Permission model and access control | [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control) |
| Registering a page in the admin UI | [Page Manager](Page-Manager) |
| Coding standards for page logic | [CODING_STANDARDS.md][cs] |

[plf]: https://github.com/elan-registry/registry/blob/main/docs/development/PAGE_LOADING_FLOW.md
[cs]: https://github.com/elan-registry/registry/blob/main/docs/development/CODING_STANDARDS.md

---

**Last Updated**: 2026-08-17
**Applies to Versions**: v2.29.0+
**UserSpice Version**: 6.x.x
**Content-Review-Status**: Reviewed — trimmed to the conceptual layer; boot sequence moved to PAGE_LOADING_FLOW.md

**Previous**: [Registry Installation](Registry-Installation) | **Home**: [Home](Home) | **Next**: [Customization and Integration Patterns](Customization-and-Integration-Patterns)
