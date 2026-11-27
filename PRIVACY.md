# Jaeger on TOS privacy policy

The NAS administrator operates Jaeger and controls access to trace ingestion and queries. Instrumented clients send service names, operation names, timestamps, resource attributes, tags and events. These values can include identifiers or request details depending on how the applications are instrumented.

Jaeger keeps traces in memory until eviction or container stop. The supplied configuration uses NAS loopback and defines no external trace destination. Clients, chosen proxies and container logs can retain operational information. The NAS administrator manages such copies and their retention.

Installation and updates may contact the TOS platform, GitHub Releases and Docker Hub. Review trace attributes before sharing outputs or logging issues.
