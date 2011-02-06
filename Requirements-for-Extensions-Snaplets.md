Things that need to be handled by Snap's extension system.

* Unified config file handling
* Integration with routes
* Handling state
  - initialize
  - reload
  - cleanup

1. Passing around in-memory application state
2. How to link up dependencies
3. How to integrate routing
4. Managing request state (may be API-level functionality)
5. On-disk stuff
6. Configuration

data AppState = AppState
  { foo :: FooState
  , bar :: BarState
  , baz :: BazState
  }

withFoo :: (ReaderT Foo m b)
        -> (ReaderT AppState m b)

data Snaplet = Snaplet {

}