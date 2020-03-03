## Heroku

The easiest way to upgrade Heroku is.

- `git clone https://github.com/PostHog/posthog.git`
- `cd posthog`
- `git remote add heroku https://git.heroku.com/[your-heroku-posthog-app-name].git`
- `git push -f heroku master`

## Upgrading from before 3 March 2020?

If you last updated PostHog before 3 March 2020, AND you have a lot of events, there is one migrations (0027) that might take a long time.

To avoid this, _before_ you migrate, run `python manage.py migrate_elementgroup` to pre-migrate elements across.

If you only have a few thousand events, you probably don't need to worry about this.