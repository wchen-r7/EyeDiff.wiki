To use this tool, Ruby 2.3.1 is required. Here's how to install that on OSX and Ubuntu:

### Step 1

On Ubuntu:

```
sudo apt-get install imagemagick libmagickwand-dev
```

On OS X:

```
gem install rmagick
gem install mini_magick
```

### Step 2

```
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
```

### Step 3

```
\curl -sSL https://get.rvm.io | bash
```

### Step 4

```
rvm install ruby-2.3.1
```

### Step 5

```
gem install bundler
```

And finally, in your terminal, do:

```
$ bundle install
```

And you are ready to go.