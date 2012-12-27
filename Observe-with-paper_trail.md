While observing models, it sometimes can be handy to have some information about a person, who made an action, or any other additional information available on the controller level.

PaperTrail usually has that information, and it can be obtained by calling `PaperTrail.whodunnit` or `PaperTrail.controller_info`.

Example:

`app/models/version_observer.rb`:
```ruby
class VersionObserver < ActiveRecord::Observer
  observe :client, :contract # observing multiple models

  # observe only #create actions here
  def after_create(record)
    # do something useful here instead
    Rails.logger.error "#{PaperTrail.whodunnit.name} created #{record}
  end
end
```

`app/config/application.rb`:
```ruby
config.active_record.observers = :version_observer
```

Note that observers are unavailable by default in Rails4, but can be added using [rails-observers](https://github.com/rails/rails-observers) gem.