This kata is to set-up RSpec and Guard so that an efficient TDD cycle is ready.  First RSpec is set-up and tested, then Guard is set-up and also tested

Source partly from: http://blog.codeship.com/install-rspec-tutorial/ and also from http://code.tutsplus.com/tutorials/testing-your-ruby-code-with-guard-rspec-pry--cms-19974 (Note: various changes were made.)


## Kata Steps

* Create ruby-app dir
* Create Gemfile, .ruby-version files
* Install bundler if not installed for the ruby version set
* Install gems via bundler

* Create .rspec file, lib and spec dirs
* Create first spec file spec/app_spec.rb
* ^^^^^ key step above ^^^^^
* Run rspec
* Solve errors one at a time, rerun rspec manually until green
[finished rspec step]

* setup guard by editing Gemfile and installing via bundler
* Create Guardfile
* ^^^^^ key step above ^^^^^
* open new tmux pane, run guard -c
* edit spec/app_spec.rb set true to false, save to smoke test
* revert change
* delete all the contents of lib/app.rb, recreate each step by red, green, refactor
[finished guard step]

## Detailed steps

`mkdir ruby-app` 
`cd ruby-app`

`vi Gemfile`

added lines:
 
source 'https://rubygems.org'
gem 'rspec' 

vi .ruby-version set it to 2.1.5 (no particular reason apart from I use many versions and know I have bundler installed for 2.1.5)

ran bundle command which installed 4 gems (RSpec 3.2.3)

ran rspec but unlike in the article there were no complaints

created spec and lib dir anyway created .rspec file and added --color option

since no complaints, went on with article so that complaints would come :)

vi spec/app_spec.rb

added lines from test example in the article but changed the assertion to RSpec 3 expect style i.e.

    describe App do
      it "should launch" do
        expect(App.launch).to be true
      end
    end

instead of App.launch.should be_true I used expect(App.launch).to be true

ran rspec got uninitialized constant App

so create App class by vi lib/app.rb and adding lines class App end

ran rspec still complains (as the article said it would) so add require 'app' to the spec file

ran rspec next error indicates we need a launch class method so added these lines inside the App class def self.launch end

ran rspec got a expected true got nil error

so added the line true inside the self.launch method

ran rspec got green pass

[finished Rspec step]

Guardfile contents

    guard :rspec, cmd: "bundle exec rspec" do
      # watch /lib/ files
      watch(%r{^lib/(.+).rb$}) do |m|
        "spec/#{m[1]}_spec.rb"
      end
 

    # watch /spec/ files
     watch(%r{^spec/(.+).rb$}) do |m|
        "spec/#{m[1]}.rb"
     end
    end

In my next run through this kata, I think I will:

    lock down the version of RSpec in the Gemfile
    set-up Guard so that I can do the cycle faster
    use it as a way to play with git rebase -i, try to make very small commits at each tiny step and then squash it down
