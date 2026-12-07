---
name: framework-first
description: Check pinned framework capabilities before writing custom parsers, routers, serializers, clients, or lifecycle adapters.
---

# Framework-first implementation

Inspect the lockfile, installed types, upstream examples, and relevant source
before recreating a framework facility. Follow the pinned version, not latest docs.

1. Trace the required behavior through the existing framework.
2. Prefer its built-in facility, then configuration or composition.
3. If neither works, demonstrate the gap with a small boundary test and add the
   narrowest adapter. Record what it owns and what the framework still handles.
4. Test the integrated behavior and remove the redundant implementation.
