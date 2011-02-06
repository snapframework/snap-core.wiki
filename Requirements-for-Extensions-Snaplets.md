Things that need to be handled by Snap's extension system.

* Unified config file handling
* Integration with routes
* Handling state

1. Passing around in-memory application state
  - initialize
  - reload
  - cleanup
2. How to link up dependencies
    Decision for now is to write manual initializers instead of automatically generating them from dependencies and a topological sort.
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

data Snaplet state = Snaplet
  { handlerInfo :: Maybe (ByteString, Snap()) -- 
  , cleanup :: IO ()
  }

initializer :: ... -> m Snaplet

initializeSessionManager :: Arguments -> m (Snaplet, SessionManagerState)

sessionManagerState <- initSnaplet $ initializeSessionManager blargh

initSnaplet :: m (Snaplet, a) -> m a
-- registration/routing table crap hidden




