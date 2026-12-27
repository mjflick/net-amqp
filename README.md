# net-amqp

A client for RabbitMQ (AMQP 0-9-1) for [Strada](https://github.com/strada-lang/strada-lang): publish with confirms, consume, acknowledge,
prefetch, exchanges and queues, transactions, heartbeats, TLS. Pure Strada, nothing to install.

```bash
pacco add net-amqp
```

```strada
use lib "pacco_modules";
use Net::AMQP::Client;

func main() int {
    my $amqp = Net::AMQP::Client->new(uri => "amqp://guest:guest@localhost/");
    my $ch = $amqp->channel();
    $ch->queue_declare("readme-jobs", durable => 1);

    # returns when the server has it, throws if it does not take it
    $ch->publish_confirmed("", "readme-jobs", "resize 17", persistent => 1);

    $ch->qos(10);
    $ch->consume("readme-jobs");
    while (defined(my $m = $ch->next(1))) {
        say($m->body());
        $m->ack();                      # or $m->reject(), $m->requeue()
    }
    $ch->queue_delete("readme-jobs");
    $amqp->close();
    return 0;
}
```

A worker with functions instead of `next()` is in the comments at the top of `lib/Net/AMQP/Client.strada`. They are the reference
(`stradadoc lib/Net/AMQP/Client.strada`, and `Client/Channel.strada` for all methods). With `amqps://` the program must also say `use IO::Socket::SSL;`.

## Limits

- After an error of the connection the program has to connect and declare its consumers again; there is no reconnect by itself.
- No background thread: heartbeats go out while a method runs. If a job takes longer than the heartbeat (60 seconds), call `$amqp->keep_alive()` in between.
- One thread for each connection. Login with a password only.

## Tested against

RabbitMQ 3.12 with and without TLS, and Python's pika for headers and properties. The tests in `t/rabbitmq.strada` need a server:

```bash
NET_AMQP_TEST_URI=amqp://guest:guest@localhost/ pacco check
```

They make and delete queues that begin with `strada-test.`. Without that, only the tests with a small server of their own run.
