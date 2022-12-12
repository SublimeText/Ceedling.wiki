## Installation of the Ceedling ruby gem

Ceedling for Sublime Text 3+ package requires a working install of the Ceedling ruby gem.

### Windows
todo

### Linux
todo

### macOS

1. Install `Fix Mac Path` Sublime Text package  
[`Fix Mac Path`](https://packagecontrol.io/packages/Fix%20Mac%20Path) sets Sublime Text `PATH` to the users shell path. This plugin allows Sublime Text to find non-system binaries on macOS.

1. Install Xcode Command Line tools  

	Open `terminal` from `Applications > Utilities` 
	
	```zsh
	xcode-select --install
	```
	 
1. Install `rbenv` 

	```zsh
	git clone https://github.com/rbenv/rbenv.git ~/.rbenv
	```

1. Add `rbenv` init to shell environment  

	**Note**  `.zprofile` **must** be used to make `rbenv` available to non-interative sessions.  
	
	```zsh
	echo 'eval "$(~/.rbenv/bin/rbenv init - zsh)"' >> ~/.zprofile
	```

1. Install ruby 3.0.x using `rbenv`

	Check latest available versions: 
	  
	```zsh
	rbenv install -l
	```
		
	then:
		
	```zsh
	rbenv install 3.0.5
	```
	
1. Set Ruby 3.0.5 as global Ruby version 
	
	```zsh
	rbenv global 3.0.5 
	ruby -v           
	```

1. Install Ceedling  

	```zsh
	gem install ceedling
	```