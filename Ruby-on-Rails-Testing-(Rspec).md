Welcome to the Terrain_Terminators wiki!
1. Open your Rails application's Gemfile, which is located in the root directory of your project.

2. Add the following line to your Gemfile within the :test and :development groups (since Factory Bot is typically used in testing and development environments):

          `gem 'factory_bot_rails'`

4. Save the Gemfile.

5. Run the following command in your project's root directory to install the gem:

        `bundle install`

This will download and install the Factory Bot gem along with any dependencies.

6. After installing the gem, you'll need to generate the necessary configuration files for Factory Bot. You can do this with the following command:

         `rails generate factory_bot:install`

This command will create a spec/support/factory_bot.rb file if you're using RSpec, or a test/support/factory_bot.rb file if you're using Minitest.
Once Factory Bot is installed and configured, you can start defining and using factories in your tests.

**N.B:** 
"Factory Bot is often used in testing environments to create test data for your Rails application, making it easier to write and maintain test cases. It's not a required component of Rails, but it's a valuable tool for testing."