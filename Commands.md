List of commands supported by sb-shovel:

0. [Help](#Help)
0. [Dump](#Dump)
0. [Empty](#Empty)
0. [Send](#Send)

## Help
When running `sb-shovel` or `sb-shovel -help`, the full usage is displayed in console, along with some basic command strings.

## Dump
Use this command to perform a local file dump of your chosen message queue. 

### Output

#### File path

Any queue content will output to a directory created by the process with the naming convention: `sb-shovel-output/sb_output_*.txt`. This is not currently configurable.

> Note: local files with the same naming pattern will be overwritten.

#### Number of messages per file

The default lines per file is set to 50. When dealing with large message contents or large queues, it may work in your favour to change this setting as follows: 

```
sb-shovel -cmd dump -conn "<connection_string>" -q queuename -dlq -out-lines 250
```

### Templating

> This is currently unavailable as of v0.2 - it is planned to reintroduce in a future release.

The dump command supports templating the output of each message by utilising Go's built in [templating package](https://pkg.go.dev/text/template)

To change the format, refer to the [azure-service-bus-go Message struct](https://pkg.go.dev/github.com/Azure/azure-service-bus-go#Message) - only the attribute name, prefixed by a `.` is required as shown below:

> Note: Message.Data is of type `[]byte`, and must first be converted to a string in order for command output to be usable / readable.

```
sb-shovel -cmd dump -conn "<connection_string>" -q queuename -dlq -template '{{.SystemProprteries.SequenceNumber}} - {{.ID}} - {{.Data | printf \"%s\"}}'
```

## Empty

This command provides the ability to delete messages from a queue, or move messages from the dead-letter queue, to the active queue.

> Note: `Issue #11 emptyAll with requeue not requeuing messages`. Providing the requeue flag may not operate as expected as of v0.3.

### Operation on a single message

To delete one message on a queue:

```
sb-shovel -cmd emptyOne -conn "<connection_string>" -q queuename
sb-shovel -cmd emptyOne -conn "<connection_string>" -q queuename -dlq
```

To requeue one message from the dead letter queue to the active queue:

```
sb-shovel -cmd emptyOne -conn "<connection_string>" -q queuename -dlq -rq
```

This operation reads a single message from the dead letter queue, then creates a new message payload and sends it to the active queue. Once sent, it will complete the original message. In effect, this increases the active queue by 1, and decreases the dead letter queue by 1.

### Operation on an entire queue

To delete all messages on a queue:

```
sb-shovel -cmd emptyAll -conn "<connection_string>" -q queuename
sb-shovel -cmd emptyAll -conn "<connection_string>" -q queuename -dlq
```

To requeue all messages from the dead letter queue to the active queue:

```
sb-shovel -cmd emptyAll -conn "<connection_string>" -q queuename -dlq -rq
```

## Send

sb-shovel also provides functionality to send `application/json` messages from a file.

```
sb-shovel -cmd sendFromFile -conn "<connection_string>" -q queuename -dir "test/messages.txt"
```
