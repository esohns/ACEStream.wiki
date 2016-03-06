Welcome to the libACEStream wiki!

TODO: runtimestatistic module needs to start the session timer in handleSessionMessage(), otherwise statistic
      session messages may get pushed before the module is on the stream (put_next() fails ATM)
