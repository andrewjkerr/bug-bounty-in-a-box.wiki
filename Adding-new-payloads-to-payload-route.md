Adding new payloads to the `/payload` route is not as simple as I would like it to be and has a couple of unfortunate "gotchas". Here's how you do it:

1. Fork this repository!
1. **Add your payload to the `/templates/payloads` directory.**
    * You'll want to determine what class of "exploit" your payload falls under and create a file called `payload.<file_format>.erb` where `<file_format>` is a `ContentType` constant when `upcase`'d.
    * Use the `<%= @callback_url %>` ERB snippet somewhere if you'd like to have a callback to the BBB server.
    * If you found the payload on the internet, add an ERB comment using `<%# Your comment! %>` with the source!
        * We want the comment to be in _Ruby_ land to make sure it's not rendered in the actual payload just in case.
    * Gotcha: you can currently only have one payload per type. This _may_ change in the future but I need to think of the right way to do it. If you have any ideas or if this is something you want to see implemented, feel free to [create an issue](https://github.com/andrewjkerr/bug-bounty-in-a-box/issues/new) for this!
1. **Add to the `supported_payloads` Hash.**
    * The "exploit" key (i.e. `xss` or `xxe`) is the sub-directory in `/templates/payloads` directory and the "type" to add to the array is the `<file_format>` from above.
1. **Test it!**
    * Use [the Docker quickstart](https://github.com/andrewjkerr/bug-bounty-in-a-box#whale-docker-quickstart) to build & run the container and then go to `localhost:4567/payload?exploit=<exploit>&type=<file_format>&target=www.example.com` to test it.
1. **Create a PR!**
    * PRs with new payloads are very welcome! Open one [here](https://github.com/andrewjkerr/bug-bounty-in-a-box/compare)!