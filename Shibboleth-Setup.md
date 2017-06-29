**DRAFT DRAFT DRAFT**

# Shibboleth Basics
Service Provider (SP)
Identity Provider (IdP)

# Step One: Install Shibboleth and Configure Apache

via https://github.com/Aethylred/puppet-shibboleth

this installs shib and runs shibd (the shibboleth daemon) - this latter can take a while to startup as it reads the very long federation config twice (test and startup)

## Manual setup



## Test it with testshib.org



## A Note about Attributes

The attributes that will be returned with the authentication response will depend on two things:

1) what the IdP supports and you negotiate for it to supply to you
2) asking for attributes in the defined way, via attributes-map.xml

There are some common attributes pre-defined in attributes-map.xml. Others will need to be added.

# Step Two: Make Shibboleth and Hyrax Play Nice

via https://github.com/toyokazu/omniauth-shibboleth

Add to Gemfile

```gem 'omniauth-shibboleth'```

configure omniauth in config/intializers/devise.rb

```stuff```

edit 
app/models/user.rb

```stuff```

app/controllers/omniauthcallbacks_controller.rb

```stuff```

config/routes.rb

```stuff```

app/views/_user_util_links.html.erb

```stuff```

add a migration

```stuff```

Current Issues in Hyku:

- Application logout destroy the session but does not log the user out of shibboleth (it can't); needs a more appropriate message on logout
- Successful login returns the user to the dashboard, but via a POST rather than a GET request

Also useful:
 
* http://www.jeesty.com/shibboleth
* https://code.tutsplus.com/articles/how-to-use-omniauth-to-authenticate-your-users--net-22094
* https://www.codementor.io/anaumov/rails-omniauth-with-devise--github-example-du107rmn7

?Hyku - pointing to multiple IdPs? for multi-tenancy
