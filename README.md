# RISE middleware

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. This repository is kept for reference and is no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

> **Security: do not deploy as-is.** This application depends on software with known, unpatched vulnerabilities, and the hosted RISE deployment was shut down for this reason. It runs on Rails 5.2.1.1, which reached end of life in June 2022 (affected by e.g. CVE-2019-5418), on Ruby 2.5, which is end of life and affected by Ruby2Shell (CVE-2026-132825 / GHSA-34m4-m9fh-gqp5) with no fix available, and behind an nginx proxy with HTTP/2 enabled on an unpinned `nginx:alpine` image (CVE-2026-123007 and CVE-2026-123633 affect builds older than nginx 1.30.7 / 1.31.9). Upgrade Ruby, Rails and nginx before running this code anywhere reachable from the internet.

The RISE platform of the Max Planck Institute for the History of Science (Department III). It is the Ruby on Rails application that ran `rise.mpiwg-berlin.mpg.de`. It catalogues collections and resources from many resource providers, handles users, organisations and access rights (including Shibboleth/SAML login, see [README-Shibboleth.md](README-Shibboleth.md)), and exposes them through the SHINE API (definitions in [`api_definitions/`](api_definitions/) and [`swagger/`](swagger/)).

## Architecture

<p align="center"><img src="docs/architecture.svg" alt="RISE and SHINE architecture: SHINE-compatible providers serve research tools directly or through a RISE middleware instance, whose API mapper translates GitHub repositories and other APIs into SHINE" width="860"></p>

Research tools (SHINE consumers) get their texts through the SHINE API. A provider that implements SHINE itself can serve research tools directly, or be catalogued by a RISE middleware instance. For sources that don't speak SHINE, such as GitHub repositories (Kanseki Repository, Esukhia) or collections with their own API (Perseus, DTS-based collections), the middleware's API mapper translates their API into SHINE; the mappers live in [`app/services/`](app/services/). The middleware also keeps the catalogue, the users and the access rights, so licensed resources are only served to authorised users.

## Development setup

You need Docker. Clone the repository and run, in the application folder:

    docker-compose up --build

The application should then be available on port 3000 of your Docker host (with Docker Desktop on a Mac: http://localhost:4000).

Next, create the database and run the migrations. Open a shell in the running web container (assuming the app folder is called `rise`):

    docker exec -it rise_web_1 bash

Then run:

    rake db:create && rake db:migrate && rake db:seed

The `docker-compose.production.yml` and `docker-compose.staging.yml` files describe the MPIWG Docker Swarm deployment. They refer to MPIWG-internal hosts and registries and will need adapting for any other environment.

## Known issues

- **`bundle install` fails as is.** `Gemfile.lock` pins `mimemagic` 0.3.4, which was removed from rubygems.org in 2021. To rebuild the app, update to `mimemagic` >= 0.3.10 (this needs the `shared-mime-info` package in the Docker image) and run `bundle update mimemagic`.
- **Commercial fonts not included.** The interface was designed with *Font Awesome 5 Pro* and *Radnika Next*. Both are commercially licensed, so they are not distributed with this repository. Without them, text falls back to the browser's sans-serif font, and some icons will not show. To restore the original look, either put licensed copies in `public/webfonts/` and `app/assets/fonts/` (the file names are listed in `.gitignore`), or change `app/assets/stylesheets/application.scss` to use the free *Font Awesome 5 Free* font provided by the `font-awesome-sass` gem.
- **Development keys.** `config/secrets.yml` contains `secret_key_base` values for development and test only. Production reads `SECRET_KEY_BASE` from the environment. Never reuse the committed values.

## License

The source code in this repository is released under the [MIT License](LICENSE). Copyright (c) 2017-2021 Max Planck Institute for the History of Science.

The Noto Serif fonts in `public/webfonts/` and `app/assets/fonts/` are by Google and are under the Apache License 2.0. Third-party Ruby gems and npm packages are installed at build time, each under its own license; all of those used at runtime are under permissive licenses (MIT, BSD, ISC or Apache-2.0).
