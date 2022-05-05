```ruby
# This appears to be thread-safe, do your own checking to confirm
PaperTrail.request(enabled: false) do
  yield
end
```