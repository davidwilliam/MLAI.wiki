# Installation Guide

The MLAI gem is designed to be easy to install and use within your Ruby projects. This guide will walk you through the steps to get MLAI up and running.

## Prerequisites

Before installing the MLAI gem, ensure that you have the following:

- **Ruby**: Make sure you have Ruby installed on your machine. The gem requires Ruby version 3.0.0 or higher.
- **Bundler**: Although not mandatory, using Bundler is recommended for managing your project's dependencies.

## Installing the Gem

### Installing via RubyGems

You can install the MLAI gem directly from RubyGems using the following command:

```bash
$ gem install ml_ai
````

This will install the latest version of the MLAI gem available on RubyGems.

# Adding to a Gemfile

If you are using Bundler, you can add MLAI to your Gemfile to manage it as a project dependency. Add the following line to your Gemfile:

```ruby
gem 'ml_ai'
```

After adding the gem to your Gemfile, run the following command to install it:

$ bundle install

## Verifying Installation

To verify that the MLAI gem has been installed correctly, you can check the installed gems list:

```bash
$ gem list ml_ai
```

Alternatively, you can require the gem in an IRB session:

```ruby
$ irb
>> require 'ml_ai'
=> true
```

If you see `true`, the gem is successfully installed and ready to use.

# Getting Started

Now that you have installed the MLAI gem, you're ready to start using it in your projects. Head over to the [Usage Guide](https://github.com/davidwilliam/MLAI/wiki/Usage-Guide) for detailed examples and instructions on how to implement various machine learning algorithms with MLAI.

If you encounter any issues during installation, please refer to the [Troubleshooting](https://github.com/davidwilliam/MLAI/wiki/Troubleshooting) page or open an issue on the [GitHub repository](https://github.com/davidwilliam/MLAI/issues).