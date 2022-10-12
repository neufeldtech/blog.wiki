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

  
## Options

So far I've considered two different options:

### Cloud Run And CockroachDB

Google Cloud Platform seems like it could deliver on most of the needs list, but may be a little more complex than I need it to be. That does remain to be seen though.

If I were to consider GCP, I'd likely try to leverage:
- [Cloud Run](https://cloud.google.com/run)
  - 2 million requests free per month
- [Cloud SQL](https://cloud.google.com/sql)
  - I thought that there was some free tier for Postgres/CloudSQL, but I cannot seem to find this right now.
- As an alternative to GCP Cloud SQL, [CockroachDB](https://www.cockroachlabs.com/lp/serverless/) has a free tier that is Postgres compatible that would probably suit my needs for $0 

In terms of the simplicity of deploying and running the above suite, I know I could certainly have the flexibility and horsepower desired, but I'm weary of the complexity of setup and maintenance.

### Fly.io

[Fly.io](https://fly.io) seems to offer some hobby-tier hosting that includes apps and datastores.

- Up to 3 shared-cpu-1x 256mb VMs
  - I don't need a lot of horsepower
- 3GB persistent volume storage (total)
  - Plenty for my small Postgres database
- 160GB outbound data transfer
  - It's an API app, not media heavy, so this should be plenty

Fly.io has got my attention as _something to try_, at least to see how simple it _appears_ via their web interface...

## Additional Learning

- Fly.io will still require me to use [Github Actions](https://fly.io/docs/app-guides/continuous-deployment-with-github-actions/) for deployment if I want things to be automated
- I'm getting a bit weary of this fly.io platform 
- GCP Cloud Run has a [Github Action](https://github.com/google-github-actions/deploy-cloudrun) available

