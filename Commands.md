List of commands supported by sb-shovel:

0. [Help](#Help)
0. [Config](#Config)
0. [Pull](#Pull)
0. [Delete](#Delete)
0. [Requeue](#Requeue)
0. [Send](#Send)
0. [Tidy](#Tidy)

## Help
When running `sb-shovel` or `sb-shovel -help`, the full usage is displayed in console, along with some basic command strings.

## Config
sb-shovel is able to persist those lengthy connection strings to make command building faster, and more concise.

Access connection strings from config by prefixing your target Service Bus' key name with `cfg|`:

`sb-shovel -cmd pull -conn cfg|KEY_NAME -q queueName -dlq`

### Add or Update Config

`sb-shovel -cmd config update KEY_NAME KEY_VALUE`

If the key does not exist, it will be added. 

If the key already exists, the value will be updated.

### List config

Displays all existing config key/values in console.

`sb-shovel -cmd config list`

### Delete from config

Deletes a config key/value pair by key name.

`sb-shovel -cmd config delete KEY_NAME`

## Pull
Use this command to perform a local file dump of your chosen message queue. 

**Required Parameters:**

- `-conn`: Service Bus Connection String
-  `-q`: Service Bus Queue Name

**Optional Parameters:**

- `-dlq`: When provided, will point to the queue's dead letter queue.
- `-out-lines`: Specify how many messages to write to a single file.

### Output

#### File path

Any queue content will output to a directory created by the process with the naming convention: `sb-shovel-output/sb_output_*.txt`. This is not currently configurable.

> Note: local files with the same naming pattern will be overwritten.

#### Number of messages per file

The default lines per file is set to 50. When dealing with large message contents or large queues, it may work in your favour to change this setting as follows: 

```
sb-shovel -cmd pull -conn "<connection_string>" -q queuename -dlq -out-lines 250
```

### Templating

> This is currently unavailable as of v0.2 - it is planned to reintroduce in a future release.

The dump command supports templating the output of each message by utilising Go's built in [templating package](https://pkg.go.dev/text/template)

To change the format, refer to the [azure-service-bus-go Message struct](https://pkg.go.dev/github.com/Azure/azure-service-bus-go#Message) - only the attribute name, prefixed by a `.` is required as shown below:

> Note: Message.Data is of type `[]byte`, and must first be converted to a string in order for command output to be usable / readable.

```
sb-shovel -cmd pull -conn "<connection_string>" -q queuename -dlq -template '{{.SystemProperties.SequenceNumber}} - {{.ID}} - {{.Data | printf \"%s\"}}'
```

## Delete

This command provides the ability to delete messages from a queue, or move messages from the dead-letter queue, to the active queue.

**Required Parameters:**

- `-conn`: Service Bus Connection String
-  `-q`: Service Bus Queue Name

**Optional Parameters:**

- `-dlq`: When provided, will point to the queue's dead letter queue.
- `-all`: When provided, will result in all messages on a queue being deleted.
- `-delay`: When provided, will implement a short sleep between message batches. This is more suitable for extremely large volumes, on high-traffic queues.

### Operation on a single message

To delete one message on a queue:

```
sb-shovel -cmd delete -conn "<connection_string>" -q queuename
sb-shovel -cmd delete -conn "<connection_string>" -q queuename -dlq
```

### Operation on an entire queue

To delete all messages on a queue:

```
sb-shovel -cmd emptyAll -conn "<connection_string>" -q queuename
sb-shovel -cmd emptyAll -conn "<connection_string>" -q queuename -dlq
```

## Requeue

Requeue reads from the source queue, and sends to the target queue. Presently, only transfers from a queue's dead-letter queue to the active queue is supported.

**Required Parameters:**

- `-conn`: Service Bus Connection String
-  `-q`: Service Bus Queue Name

**Optional Parameters:**

- `-dlq`: When provided, will point to the queue's dead letter queue.
- `-all`: When provided, will result in all messages on a queue being deleted.

To requeue one message from the dead letter queue to the active queue:

```
sb-shovel -cmd requeue -conn "<connection_string>" -q queuename -dlq
```

This operation reads a single message from the dead letter queue, then creates a new message payload and sends it to the active queue. Once sent, it will complete the original message. In effect, this increases the active queue by 1, and decreases the dead letter queue by 1.

To requeue all of the dead letter queue to the active queue:

```
sb-shovel -cmd requeue -conn "<connection_string>" -q queuename -dlq -all
```

This will read and resend all messages on a defined queue to its active counterpart. All messages on the source queue (the dead letter queue) are completed as a result of this action.

## Send

sb-shovel also provides functionality to send `application/json` messages from a file.

**Required Parameters:**

- `-conn`: Service Bus Connection String
-  `-q`: Service Bus Queue Name
- `-dir`: Relative or absolute path of the file containing JSON messages to send

**Optional Parameters:**

- `-dlq`: When provided, will point to the queue's dead letter queue.

```
sb-shovel -cmd send -conn "<connection_string>" -q queuename -dir "test/messages.txt"
```

## Tidy

The tidy command is designed to filter messages on a queue by matching each payload against a provided regex pattern.

It's intended use case is to delete only messages containing a known, bad pattern (e.g. templated test data). Doing so enables the user to narrow down messages which require further action. e.g. to pull and triage, or to requeue.

**Required Parameters:**

- `-conn`: Service Bus Connection String
-  `-q`: Service Bus Queue Name
- `-pattern`: Regex pattern to match against messages

**Optional Parameters:**

- `-dlq`: When provided, will point to the queue's dead letter queue.
- `-x`: When provided, the destructive action is performed.

To run and test your regex pattern:

`sb-shovel -cmd tidy -conn "<connection_string>" -q queuename -pattern "ab+c"`

Running as above will peek messages on the specified queue, and match against the pattern. No messages are deleted. This is referred to as a "dry run".

The above command provides a log notifying the user of its read-only functionality. To run the command and delete the messages, do the following:

`sb-shovel -cmd tidy -conn "<connection_string>" -q queuename -pattern "ab+c" -x`

The only way to trigger a delete on a matched regex pattern is to provide the `-x` flag, as shown above.
