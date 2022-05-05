```ruby
# This appears to be thread-safe, do your own checking to confirm
PaperTrail.request(enabled: false) do
  # Do some work you don't want PaperTrail to store versions for
end
```