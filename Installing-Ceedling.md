These instructions reflect the setup used for testing Ceedling for Sublime Text.

For Linux and macOS the procedure roughly follows the [`rbenv`](https://github.com/rbenv/rbenv#basic-git-checkout) and [`ruby-build`](https://github.com/rbenv/ruby-build#clone-as-rbenv-plugin-using-git) git install instructions. 

The primary deviation is that rbenv init code is placed in ~/.bash_profile or ~/.zprofile. 
This change makes the PATH information available to Sublime Text.

### Debian/Ubuntu Linux
`rbenv` packages for Debian and Ubuntu are out-of-date. Recommended install is using `git`

1. Install Ruby Build depends
	
	```sh
	sudo apt-get install autoconf bison patch build-essential rustc libssl-dev libyaml-dev libreadline6-dev zlib1g-dev libgmp-dev libncurses5-dev libffi-dev libgdbm6 libgdbm-dev libdb-dev uuid-dev
	```

1. Install `rbenv` and `ruby-build` 

	```sh
	git clone https://github.com/rbenv/rbenv.git ~/.rbenv
	git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build 
	 ```

1. Run  

	```sh
	rbenv init
	```

	Place the suggested command in `.bash_profile` or `.zprofile`. This is required when using `rbenv` for non-interactive sessions.

1. Install ruby 3.0.x using `rbenv`

	Check latest available versions: 
	  
	```sh
	rbenv install -l
	```
		
	then:
		
	```sh
	rbenv install 3.0.5
	```
	
1. Set Ruby 3.0.5 as global Ruby version 
	
	```sh
	rbenv global 3.0.5 
	ruby -v           
	```

1. Install Ceedling  

	```sh
	gem install ceedling
	```

### macOS

1. Install `Fix Mac Path` Sublime Text package  
[`Fix Mac Path`](https://packagecontrol.io/packages/Fix%20Mac%20Path) sets Sublime Text `PATH` to the users shell path. This plugin allows Sublime Text to find non-system binaries on macOS.

1. Install Xcode Command Line tools  

	Open `terminal` from `Applications > Utilities` 
	
	```sh
	xcode-select --install
	```
	 
1. Install `rbenv` and `ruby-build`

	```sh
	git clone https://github.com/rbenv/rbenv.git ~/.rbenv
	git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build 
	```

1. Add `rbenv` init to shell environment  

	**Note**  `.zprofile` **must** be used to make `rbenv` available to non-interactive sessions.  
	
	```sh
	echo 'eval "$(~/.rbenv/bin/rbenv init - zsh)"' >> ~/.zprofile
	```

1. Install ruby 3.0.x using `rbenv`

	Check latest available versions: 
	  
	```sh
	rbenv install -l
	```
		
	then:
		
	```sh
	rbenv install 3.0.5
	```
	
1. Set Ruby 3.0.5 as global Ruby version 
	
	```sh
	rbenv global 3.0.5 
	ruby -v           
	```

1. Install Ceedling  

	```sh
	gem install ceedling
	```