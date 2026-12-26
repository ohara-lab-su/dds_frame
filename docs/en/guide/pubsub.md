# Publish/Subscribe

The experimental Publish/Subscribe interface sends values to all matching
subscribers. Start the reader first in one terminal.

```bash
python examples/subscriber.py
```

Start the writer in another terminal.

```bash
python examples/publisher.py
```

Create a `Subscriber(topic)` and keep it listening with
`subscriber.receive(timeout=2)` for a two-second wait per sample.
In the writer process, create a `Publisher(topic)` once and call
`publisher.publish(value)` for each update.

Both use `counter/state` in the default domain. The DDS topic name is
`dds_frame/pubsub/counter/state`. The publisher sends a dictionary once
per second, from `{"value": 0}` through `{"value": 9}`. The subscriber prints
each received value and continues waiting after the publisher exits.

`Subscriber.receive()` waits indefinitely. Specify a timeout in seconds
to bound the wait. Zero polls immediately. If no value is available by
the deadline, the call raises `TimeoutError`. The interface does not expose
detailed QoS settings. A late subscriber may miss earlier samples. Check
deadline, reliability and durability requirements for real-time use.
