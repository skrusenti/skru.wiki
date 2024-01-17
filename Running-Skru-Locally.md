## Running the Frontend
If you've downloaded the [[Dependencies]] and [Cloned the Repository](https://github.com/skrusenti/skru/Interacting-with-the-Source-Code#cloning-the-source-code), this part should be pretty easy. Use npm to install dependencies and run the project:

	npm i
	npm run dev

Now, you should have our SvelteKit instance running from the terminal. Node will automatically refresh your SvelteKit bundle when you change the source code. If these commands don't work, ensure you've set up the development dependencies and are on the right git branch.

If you're working on the canvas or any functions in our Rust `/core` directory, you'll need to manually re-compile the core library:

	cargo build

This will eventually be re-compiled automatically, I'm working on it.

## Interacting with the Skrudriver Backend
If you need any functionality from the Skrudriver API, you'll need to run a local instance of Skrudriver. To set up a local instance of the Skru client, see the [Skrudriver wiki](https://github.com/skrusenti/skrudriver/wiki).