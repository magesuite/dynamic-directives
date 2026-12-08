# MageSuite_DynamicDirectives

## Overview

- Module: `MageSuite_DynamicDirectives`
- Namespace: `MageSuite\DynamicDirectives`
- Package: `creativestyle/magesuite-dynamic-directives`
- GitLab repo: `magesuite/dynamic-directives`
- Project: reusable MageSuite module
- Depends on: nothing beyond the framework

## Summary

Small framework for `{{identifier attr="value"}}` placeholders in text: `Service/DirectiveApplier.php` finds directives registered in `Model/Pool.php`, replaces each with the value of its directive class and collects cache identities. It has no entry point of its own; content constructor components (`{{store}}`, `{{block}}`, `{{price}}`, `{{discountPercentage}}`) and the SEO product/category meta tag generation modules register their directives in the pool and call the applier.

## Features

### 1. Directive parsing and replacement

- Entry: `Service/DirectiveApplier.php::apply()`; `Model/Parser.php`; directive classes extend `Model/Directive.php` and override `getValue()` / `getIdentities()`
- Registration: add `identifier => class name` to the `directives` argument of `MageSuite\DynamicDirectives\Model\Pool` in the consuming module's `di.xml`; `Pool::create()` builds a new instance per occurrence via `ObjectManager::create()`
- Logic:
  - the whole text is `html_entity_decode()`d first, also when it holds no directive (lets directives typed in WYSIWYG editors with `&quot;` match)
  - pattern `{{name args}}`; identifiers not in the pool are left untouched (so Magento's own `{{var}}`, `{{widget}}` etc. pass through); pool names `store` and `block` shadow Magento's template directives of the same name in every text passed to the applier
  - arguments: only `name="value"` pairs are read (single-quoted or unquoted values are dropped); values are XML-escaped before `SimpleXMLElement` parses them (LP-559, KRG-1236: `&` broke CMS content), split on the first `=` only (MGS-5874)
  - a directive whose `getValue()` throws is replaced by an empty string; the exception is not logged
- Gotchas:
  - an argument value cannot contain `}` (the directive pattern stops there)
  - identities accumulate in the shared applier instance; callers must call `clearIdentities()` before applying, as `magesuite-content-constructor-frontend` `Plugin/Block/Component/AbstractComponent/ResolveDirectives.php` does
  - consumers: `magesuite-content-constructor-frontend`, `magesuite-seo-product-metatag-generation`, `magesuite-seo-category-metatag-generation`; changing parsing affects CMS content and meta tags of all of them

## Dead code

- `Model/Directives/Sample.php` is registered in production `etc/di.xml` as `sample` and returns `null`, so `{{sample ...}}` in any processed text is replaced by an empty string; it exists for the tests

## Tests

- `Test/Unit/Model/ParserTest.php` (multiple directives, escaping of `'&><`, `=` in values) and `Test/Unit/Service/DirectiveApplierTest.php` (replacement, exception gives empty string); both use `Magento\TestFramework\ObjectManager`, so they need the integration test bootstrap
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-dynamic-directives/Test/` (run as in `mgs-cli`)
