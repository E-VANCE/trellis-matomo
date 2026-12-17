# Trellis Matomo

> Installing Matomo for Trellis (via Ansible)

## Installation

This Ansible-role for [Trellis](https://roots.io/trellis) installs the latest on-premise version of [Matomo](https://matomo.org/), the GDPR- and CCPA-compliant web analytics tool.

Add the role to the `galaxy.yml` file of Trellis:

```yaml
- name: trellis-matomo
  src: https://github.com/E-VANCE/trellis-matomo
  type: git
  version: '0.6'
```

Run `ansible-galaxy install -r galaxy.yml` (or `trellis galaxy install` is you have [trellis-cli](https://github.com/roots/trellis-cli)) to install the new role.

Then, add the role into `server.yml` and/or `dev.yml`, after `wordpress-setup`:

```yaml
roles:
    ... other Trellis roles ...
    - { role: trellis-matomo, tags: [matomo]}
```

To install Matomo on one environment only, add a condition, e.g. `- { role: trellis-matomo, tags: [matomo], when: env == 'production' }`.

The role has no handlers of its own. It notifies the `reload nginx` handler (which runs `nginx -t` before the reload) and the `reload php-fpm` handler of Trellis's `common` role, so it must run in a play that includes `common` (`server.yml` and `dev.yml` do). Up to version 0.5 the role defined its own handlers with these names. They replaced Trellis's handlers in the whole play: with a `when` on the role, Nginx and PHP-FPM were not reloaded on the other environments, and on the selected environment Nginx was reloaded without `nginx -t`.

After adding the role to the above file(s) and running the install, provision your Vagrant box via `vagrant reload --provision` (if it's running) or `vagrant provision` (if it's not). If you haven't provisioned the box yet simply run `vagrant up`.

If you have [trellis-cli](https://github.com/roots/trellis-cli) installed – which is highly recommended – then just use `trellis up` / `trellis vm start` or  `trellis provision {ENV}`.

## Configuration

### Group vars

You define the following credentials for Matomo in your `group_vars/*/wordpress_sites.yml` & `group_vars/*/vault.yml`:

**wordpress_sites.yml**

Variable | Value / Comment
--- | ---
`db.user` | The database-user you want to create for the Matomo DB
`paths.addons` | The path where Matomo should be installed within your Trellis project – will resolve to `/srv/www/website.com/{{ addons_path }}`
`paths.matomo` | The path where Matomo should be reachable within your website, e.g. **website.com/{{ matomo_path }}**

Example:

```yaml
[...]
wordpress_sites:
  website.com:
    site_hosts: [...]
    [...]
    matomo:
      db:
        user: matomo
      paths:
        addons: addons
        matomo: analytics # Used for accessing Matomo via /your-endpoint
```

**vault.yml**

Variable | Value / Comment
--- | ---
`db.password` | The database-password you want to use for the Matomo DB

Example:

```yaml
[...]
vault_wordpress_sites:
  website.com:
    env:
      [...]
    matomo:
      db:
        password: XXXXXX
```

### Deployments

In order to make sure that every new release has a corresponding symlink set that points towards the Matomo installation, add the following [deploy hook](https://roots.io/trellis/docs/deployments/#hooks):

`deploy-hooks/share-after.yml`

```yaml
- name: Create symlink to Matomo
  file:
    path: "{{ deploy_helper.new_release_path }}/{{ item.value.public_path | default('web') }}/{{ item.value.matomo.paths.matomo }}"
    src: "{{ project_root }}/{{ item.value.matomo.paths.addons }}/matomo"
    state: link
  loop: "{{ wordpress_sites | dict2items }}"
  loop_control:
    label: "{{ item.key }}"
```

## Setup & Connection

Follow the installation instructions that are being output via **trellis-matomo: Explain next steps**.

In order to hook up the newly created Matomo-instance to your WordPress (multi-)site, make sure to install the [Connect Matomo](https://wordpress.org/plugins/wp-piwik/)-plugin:

`composer require wpackagist-plugin/wp-piwik`

## Security

This role automatically deploys an Nginx config snippet to `/etc/nginx/includes.d/<site>/matomo.conf` that restricts public access to Matomo's private directories and files. Specifically, it:

- **Denies access** to the `config`, `tmp`, `core`, and `lang` directories
- **Restricts PHP execution** to only the entry-point files Matomo requires (`index.php`, `matomo.php`, `piwik.php`, `js/index.php`, `plugins/HeatmapSessionRecording/configs.php`); all other `.php` files return 403
- **Denies access** to the `libs`, `vendor`, `misc`, and `node_modules` directories
- **Blocks `.ht` files**

This config is loaded via Trellis's `includes.d` mechanism, which is included in the site's `server {}` block before the generic PHP handler.

**A note on `nginx_includes_d_cleanup`:** Trellis can clean up unmanaged files in `includes.d` when this variable is enabled. Because this role runs *after* `wordpress-setup` in `server.yml`, the config is re-deployed after any cleanup pass. If you run the roles in a non-standard order, you may need to set `nginx_includes_d_cleanup: false` or place the template in your local `nginx-includes` directory instead.

### Known limitations

- This role currently does not cater for subdomain installations (matomo.example.com)
