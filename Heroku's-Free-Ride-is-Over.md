# Heroku's Free Ride is Over

As of November 28, 2022, Heroku will be discontinuing free-as-in-beer plans for web apps and databases. This has been where I've been hosting the [secretmessage.xyz](https://secretmessage.xyz) backend for several years now.

I need to make some decisions about what to do before the cutoff date, or face downtime for my application. What follows here is the live stream of consciousness of these decisions and the migration path... seriously, I'm writing this on the fly. Here we go.

## The Current Setup

- A [go webapp](https://github.com/neufeldtech/secretmessage-go) hosted on the Heroku hobby tier (or whatever the free one is called)
- Heroku free/hobby Postgres

The app is used by a bunch of organizations, but usage is within such bounds that the free tiers of both the dyno and the database are not an issue.

## My Needs

- Simplicity: Currently an SRE by trade, I don't want to spend extra evenings/weekends fiddling with deploy scripts, monitoring, or drowning in API docs from $BIG_CLOUD per se.
  - Deploying straight from Github without me having to configure any Github actions would be a bonus
- Stability: See first point regarding being an SRE by trade. I don't want to babysit this thing, which is also why I don't want to host it on my 'home lab'
- Free-as-in-beer: I don't make any money off this app, nor do I plan to monetize it at this time, so if it doesn't cost me additional cash to keep it running, that's the ideal situation.
- Datastore: Postgres with 10k rows (just like Heroku limit was) would be enough. I just need some basic persistence, nothing super fancy

  


