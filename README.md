# RISE middleware

> **Project status: retired.** The [RISE & SHINE project](https://www.mpiwg-berlin.mpg.de/research/projects/rise-and-shine-research-infrastructure-study-eurasia) at the Max Planck Institute for the History of Science (MPIWG) has ended. This repository is kept for reference and is no longer maintained: issues and pull requests will not be answered. The hosted RISE services at `rise.mpiwg-berlin.mpg.de` may no longer be available.

The RISE platform of the Max Planck Institute for the History of Science (Department III). It is the Ruby on Rails application behind `rise.mpiwg-berlin.mpg.de`. It catalogues collections and resources from many resource providers, handles users, organisations and access rights (including Shibboleth/SAML login, see [README-Shibboleth.md](README-Shibboleth.md)), and exposes them through the SHINE API (definitions in [`api_definitions/`](api_definitions/) and [`swagger/`](swagger/)).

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
