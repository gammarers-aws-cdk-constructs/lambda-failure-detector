# API Reference <a name="API Reference" id="api-reference"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### LambdaFailureDetector <a name="LambdaFailureDetector" id="lambda-failure-detector.LambdaFailureDetector"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable

CloudWatch failure detection for a Lambda function.

Always creates platform `AWS/Lambda` `Errors` and `Throttles` alarms.
Optionally creates DeadLetterErrors, DestinationDeliveryFailures, and IteratorAge
alarms, plus one metric filter and alarm per {@link LogFailureFilter}.
Optionally creates a composite alarm that fires when any of those child alarms
is in ALARM. Each alarm gets a default description that includes the function
name and the metric or filter id. Does not create a log group or set its
retention. Does not create an SNS topic; pass
{@link LambdaFailureDetectorProps.topic} to attach notifications.

#### Initializers <a name="Initializers" id="lambda-failure-detector.LambdaFailureDetector.Initializer"></a>

```typescript
import { LambdaFailureDetector } from 'lambda-failure-detector'

new LambdaFailureDetector(scope: Construct, id: string, props: LambdaFailureDetectorProps)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | - Parent construct. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.id">id</a></code> | <code>string</code> | - Construct id. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.props">props</a></code> | <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps">LambdaFailureDetectorProps</a></code> | - SNS topic, Lambda function, optional log group and log filters, alarm settings, composite alarm flag, and alarm identity. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

Parent construct.

---

##### `id`<sup>Required</sup> <a name="id" id="lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.id"></a>

- *Type:* string

Construct id.

---

##### `props`<sup>Required</sup> <a name="props" id="lambda-failure-detector.LambdaFailureDetector.Initializer.parameter.props"></a>

- *Type:* <a href="#lambda-failure-detector.LambdaFailureDetectorProps">LambdaFailureDetectorProps</a>

SNS topic, Lambda function, optional log group and log filters, alarm settings, composite alarm flag, and alarm identity.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.findLogFilterAlarm">findLogFilterAlarm</a></code> | Returns the log-filter alarm for the given filter id, or undefined when missing. |

---

##### `toString` <a name="toString" id="lambda-failure-detector.LambdaFailureDetector.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="lambda-failure-detector.LambdaFailureDetector.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="lambda-failure-detector.LambdaFailureDetector.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `findLogFilterAlarm` <a name="findLogFilterAlarm" id="lambda-failure-detector.LambdaFailureDetector.findLogFilterAlarm"></a>

```typescript
public findLogFilterAlarm(id: string): Alarm
```

Returns the log-filter alarm for the given filter id, or undefined when missing.

###### `id`<sup>Required</sup> <a name="id" id="lambda-failure-detector.LambdaFailureDetector.findLogFilterAlarm.parameter.id"></a>

- *Type:* string

Same as {@link LogFailureFilter.id}.

---

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |

---

##### `isConstruct` <a name="isConstruct" id="lambda-failure-detector.LambdaFailureDetector.isConstruct"></a>

```typescript
import { LambdaFailureDetector } from 'lambda-failure-detector'

LambdaFailureDetector.isConstruct(x: any)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="lambda-failure-detector.LambdaFailureDetector.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.lambdaErrorsAlarm">lambdaErrorsAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Fires when the Lambda `Errors` metric is non-zero. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.lambdaThrottlesAlarm">lambdaThrottlesAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Fires when the Lambda `Throttles` metric is non-zero. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.logFilterAlarms">logFilterAlarms</a></code> | <code><a href="#lambda-failure-detector.LogFailureAlarm">LogFailureAlarm</a>[]</code> | Alarms for each log filter, in the same order as {@link LambdaFailureDetectorProps.logFailureFilters}. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.alarmTopic">alarmTopic</a></code> | <code>aws-cdk-lib.aws_sns.ITopic</code> | SNS topic used for alarm actions, when configured. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.compositeFailureAlarm">compositeFailureAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.CompositeAlarm</code> | Composite alarm that fires when any child failure alarm is in ALARM, when opted in. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.deadLetterErrorsAlarm">deadLetterErrorsAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Fires when `DeadLetterErrors` is non-zero, when opted in. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.destinationDeliveryFailuresAlarm">destinationDeliveryFailuresAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Fires when `DestinationDeliveryFailures` is non-zero, when opted in. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.iteratorAgeAlarm">iteratorAgeAlarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Fires when stream `IteratorAge` reaches the configured threshold, when opted in. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetector.property.logGroup">logGroup</a></code> | <code>aws-cdk-lib.aws_logs.ILogGroup</code> | Log group used for log metric filters, when log filters are configured. |

---

##### `node`<sup>Required</sup> <a name="node" id="lambda-failure-detector.LambdaFailureDetector.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `lambdaErrorsAlarm`<sup>Required</sup> <a name="lambdaErrorsAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.lambdaErrorsAlarm"></a>

```typescript
public readonly lambdaErrorsAlarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Fires when the Lambda `Errors` metric is non-zero.

---

##### `lambdaThrottlesAlarm`<sup>Required</sup> <a name="lambdaThrottlesAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.lambdaThrottlesAlarm"></a>

```typescript
public readonly lambdaThrottlesAlarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Fires when the Lambda `Throttles` metric is non-zero.

---

##### `logFilterAlarms`<sup>Required</sup> <a name="logFilterAlarms" id="lambda-failure-detector.LambdaFailureDetector.property.logFilterAlarms"></a>

```typescript
public readonly logFilterAlarms: LogFailureAlarm[];
```

- *Type:* <a href="#lambda-failure-detector.LogFailureAlarm">LogFailureAlarm</a>[]

Alarms for each log filter, in the same order as {@link LambdaFailureDetectorProps.logFailureFilters}.

---

##### `alarmTopic`<sup>Optional</sup> <a name="alarmTopic" id="lambda-failure-detector.LambdaFailureDetector.property.alarmTopic"></a>

```typescript
public readonly alarmTopic: ITopic;
```

- *Type:* aws-cdk-lib.aws_sns.ITopic

SNS topic used for alarm actions, when configured.

---

##### `compositeFailureAlarm`<sup>Optional</sup> <a name="compositeFailureAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.compositeFailureAlarm"></a>

```typescript
public readonly compositeFailureAlarm: CompositeAlarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.CompositeAlarm

Composite alarm that fires when any child failure alarm is in ALARM, when opted in.

---

##### `deadLetterErrorsAlarm`<sup>Optional</sup> <a name="deadLetterErrorsAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.deadLetterErrorsAlarm"></a>

```typescript
public readonly deadLetterErrorsAlarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Fires when `DeadLetterErrors` is non-zero, when opted in.

---

##### `destinationDeliveryFailuresAlarm`<sup>Optional</sup> <a name="destinationDeliveryFailuresAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.destinationDeliveryFailuresAlarm"></a>

```typescript
public readonly destinationDeliveryFailuresAlarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Fires when `DestinationDeliveryFailures` is non-zero, when opted in.

---

##### `iteratorAgeAlarm`<sup>Optional</sup> <a name="iteratorAgeAlarm" id="lambda-failure-detector.LambdaFailureDetector.property.iteratorAgeAlarm"></a>

```typescript
public readonly iteratorAgeAlarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Fires when stream `IteratorAge` reaches the configured threshold, when opted in.

---

##### `logGroup`<sup>Optional</sup> <a name="logGroup" id="lambda-failure-detector.LambdaFailureDetector.property.logGroup"></a>

```typescript
public readonly logGroup: ILogGroup;
```

- *Type:* aws-cdk-lib.aws_logs.ILogGroup

Log group used for log metric filters, when log filters are configured.

Undefined when there are no log filters.

---


## Structs <a name="Structs" id="Structs"></a>

### AlarmConfig <a name="AlarmConfig" id="lambda-failure-detector.AlarmConfig"></a>

CloudWatch alarm settings for failure metrics.

Omitted fields keep the construct defaults
(threshold 1, period 5 minutes, evaluationPeriods 1,
treatMissingData `NOT_BREACHING`).
`threshold` applies to sum metrics only; IteratorAge uses
{@link PlatformMetricsOptions.iteratorAgeThreshold}.

#### Initializer <a name="Initializer" id="lambda-failure-detector.AlarmConfig.Initializer"></a>

```typescript
import { AlarmConfig } from 'lambda-failure-detector'

const alarmConfig: AlarmConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.AlarmConfig.property.evaluationPeriods">evaluationPeriods</a></code> | <code>number</code> | Number of periods that must breach before the alarm fires. |
| <code><a href="#lambda-failure-detector.AlarmConfig.property.period">period</a></code> | <code>aws-cdk-lib.Duration</code> | Metric period used by the alarm. |
| <code><a href="#lambda-failure-detector.AlarmConfig.property.threshold">threshold</a></code> | <code>number</code> | Alarm threshold for sum metrics. |
| <code><a href="#lambda-failure-detector.AlarmConfig.property.treatMissingData">treatMissingData</a></code> | <code>aws-cdk-lib.aws_cloudwatch.TreatMissingData</code> | How missing datapoints are treated. |

---

##### `evaluationPeriods`<sup>Optional</sup> <a name="evaluationPeriods" id="lambda-failure-detector.AlarmConfig.property.evaluationPeriods"></a>

```typescript
public readonly evaluationPeriods: number;
```

- *Type:* number
- *Default:* 1

Number of periods that must breach before the alarm fires.

---

##### `period`<sup>Optional</sup> <a name="period" id="lambda-failure-detector.AlarmConfig.property.period"></a>

```typescript
public readonly period: Duration;
```

- *Type:* aws-cdk-lib.Duration
- *Default:* Duration.minutes(5)

Metric period used by the alarm.

---

##### `threshold`<sup>Optional</sup> <a name="threshold" id="lambda-failure-detector.AlarmConfig.property.threshold"></a>

```typescript
public readonly threshold: number;
```

- *Type:* number
- *Default:* 1

Alarm threshold for sum metrics.

---

##### `treatMissingData`<sup>Optional</sup> <a name="treatMissingData" id="lambda-failure-detector.AlarmConfig.property.treatMissingData"></a>

```typescript
public readonly treatMissingData: TreatMissingData;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.TreatMissingData
- *Default:* TreatMissingData.NOT_BREACHING

How missing datapoints are treated.

---

### AlarmIdentity <a name="AlarmIdentity" id="lambda-failure-detector.AlarmIdentity"></a>

Optional name and description overrides for one generated alarm.

#### Initializer <a name="Initializer" id="lambda-failure-detector.AlarmIdentity.Initializer"></a>

```typescript
import { AlarmIdentity } from 'lambda-failure-detector'

const alarmIdentity: AlarmIdentity = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.AlarmIdentity.property.alarmDescription">alarmDescription</a></code> | <code>string</code> | CloudWatch alarm description. |
| <code><a href="#lambda-failure-detector.AlarmIdentity.property.alarmName">alarmName</a></code> | <code>string</code> | CloudWatch alarm name. |

---

##### `alarmDescription`<sup>Optional</sup> <a name="alarmDescription" id="lambda-failure-detector.AlarmIdentity.property.alarmDescription"></a>

```typescript
public readonly alarmDescription: string;
```

- *Type:* string

CloudWatch alarm description.

When omitted, the construct uses a default that includes the function name
and the metric name or log filter id.

---

##### `alarmName`<sup>Optional</sup> <a name="alarmName" id="lambda-failure-detector.AlarmIdentity.property.alarmName"></a>

```typescript
public readonly alarmName: string;
```

- *Type:* string

CloudWatch alarm name.

When omitted, {@link LambdaFailureDetectorProps.alarmNamePrefix} is used
when set. Otherwise CloudFormation auto-naming is kept.

---

### AlarmTag <a name="AlarmTag" id="lambda-failure-detector.AlarmTag"></a>

One tag applied to every alarm created by {@link LambdaFailureDetector}.

#### Initializer <a name="Initializer" id="lambda-failure-detector.AlarmTag.Initializer"></a>

```typescript
import { AlarmTag } from 'lambda-failure-detector'

const alarmTag: AlarmTag = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.AlarmTag.property.key">key</a></code> | <code>string</code> | Tag key. |
| <code><a href="#lambda-failure-detector.AlarmTag.property.value">value</a></code> | <code>string</code> | Tag value. |

---

##### `key`<sup>Required</sup> <a name="key" id="lambda-failure-detector.AlarmTag.property.key"></a>

```typescript
public readonly key: string;
```

- *Type:* string

Tag key.

---

##### `value`<sup>Required</sup> <a name="value" id="lambda-failure-detector.AlarmTag.property.value"></a>

```typescript
public readonly value: string;
```

- *Type:* string

Tag value.

---

### FailureAlarmIdentityOptions <a name="FailureAlarmIdentityOptions" id="lambda-failure-detector.FailureAlarmIdentityOptions"></a>

Per-alarm name and description overrides for platform and composite alarms.

Log-filter overrides live on {@link LogFailureFilter}.

#### Initializer <a name="Initializer" id="lambda-failure-detector.FailureAlarmIdentityOptions.Initializer"></a>

```typescript
import { FailureAlarmIdentityOptions } from 'lambda-failure-detector'

const failureAlarmIdentityOptions: FailureAlarmIdentityOptions = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.compositeFailure">compositeFailure</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the composite failure alarm. |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.deadLetterErrors">deadLetterErrors</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the `DeadLetterErrors` alarm. |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.destinationDeliveryFailures">destinationDeliveryFailures</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the `DestinationDeliveryFailures` alarm. |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.errors">errors</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the `Errors` alarm. |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.iteratorAge">iteratorAge</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the `IteratorAge` alarm. |
| <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions.property.throttles">throttles</a></code> | <code><a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a></code> | Overrides for the `Throttles` alarm. |

---

##### `compositeFailure`<sup>Optional</sup> <a name="compositeFailure" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.compositeFailure"></a>

```typescript
public readonly compositeFailure: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the composite failure alarm.

---

##### `deadLetterErrors`<sup>Optional</sup> <a name="deadLetterErrors" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.deadLetterErrors"></a>

```typescript
public readonly deadLetterErrors: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the `DeadLetterErrors` alarm.

---

##### `destinationDeliveryFailures`<sup>Optional</sup> <a name="destinationDeliveryFailures" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.destinationDeliveryFailures"></a>

```typescript
public readonly destinationDeliveryFailures: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the `DestinationDeliveryFailures` alarm.

---

##### `errors`<sup>Optional</sup> <a name="errors" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.errors"></a>

```typescript
public readonly errors: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the `Errors` alarm.

---

##### `iteratorAge`<sup>Optional</sup> <a name="iteratorAge" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.iteratorAge"></a>

```typescript
public readonly iteratorAge: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the `IteratorAge` alarm.

---

##### `throttles`<sup>Optional</sup> <a name="throttles" id="lambda-failure-detector.FailureAlarmIdentityOptions.property.throttles"></a>

```typescript
public readonly throttles: AlarmIdentity;
```

- *Type:* <a href="#lambda-failure-detector.AlarmIdentity">AlarmIdentity</a>

Overrides for the `Throttles` alarm.

---

### LambdaFailureDetectorProps <a name="LambdaFailureDetectorProps" id="lambda-failure-detector.LambdaFailureDetectorProps"></a>

Props for {@link LambdaFailureDetector}.

#### Initializer <a name="Initializer" id="lambda-failure-detector.LambdaFailureDetectorProps.Initializer"></a>

```typescript
import { LambdaFailureDetectorProps } from 'lambda-failure-detector'

const lambdaFailureDetectorProps: LambdaFailureDetectorProps = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.lambdaFunction">lambdaFunction</a></code> | <code>aws-cdk-lib.aws_lambda.IFunction</code> | Lambda function whose platform failure metrics are alarmed. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.alarmConfig">alarmConfig</a></code> | <code><a href="#lambda-failure-detector.AlarmConfig">AlarmConfig</a></code> | Shared CloudWatch alarm settings for failure alarms. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.alarmIdentity">alarmIdentity</a></code> | <code><a href="#lambda-failure-detector.FailureAlarmIdentityOptions">FailureAlarmIdentityOptions</a></code> | Per-alarm name and description overrides for platform and composite alarms. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.alarmNamePrefix">alarmNamePrefix</a></code> | <code>string</code> | Prefix used to name generated alarms as `{prefix}-{suffix}`. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.alarmTags">alarmTags</a></code> | <code><a href="#lambda-failure-detector.AlarmTag">AlarmTag</a>[]</code> | Tags applied to every alarm created by this construct, including the composite alarm. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.createCompositeFailureAlarm">createCompositeFailureAlarm</a></code> | <code>boolean</code> | Create one composite alarm that fires when any child failure alarm is in ALARM. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.logFailureFilters">logFailureFilters</a></code> | <code><a href="#lambda-failure-detector.LogFailureFilter">LogFailureFilter</a>[]</code> | Log-based failure filters. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.logGroup">logGroup</a></code> | <code>aws-cdk-lib.aws_logs.ILogGroup</code> | Log group read by {@link LambdaFailureDetectorProps.logFailureFilters}. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.platformMetrics">platformMetrics</a></code> | <code><a href="#lambda-failure-detector.PlatformMetricsOptions">PlatformMetricsOptions</a></code> | Opt-in platform metrics beyond the standard `Errors` and `Throttles` alarms. |
| <code><a href="#lambda-failure-detector.LambdaFailureDetectorProps.property.topic">topic</a></code> | <code>aws-cdk-lib.aws_sns.ITopic</code> | SNS topic for alarm actions, including log failure filters. |

---

##### `lambdaFunction`<sup>Required</sup> <a name="lambdaFunction" id="lambda-failure-detector.LambdaFailureDetectorProps.property.lambdaFunction"></a>

```typescript
public readonly lambdaFunction: IFunction;
```

- *Type:* aws-cdk-lib.aws_lambda.IFunction

Lambda function whose platform failure metrics are alarmed.

---

##### `alarmConfig`<sup>Optional</sup> <a name="alarmConfig" id="lambda-failure-detector.LambdaFailureDetectorProps.property.alarmConfig"></a>

```typescript
public readonly alarmConfig: AlarmConfig;
```

- *Type:* <a href="#lambda-failure-detector.AlarmConfig">AlarmConfig</a>
- *Default:* threshold 1, period 5 minutes, evaluationPeriods 1, treatMissingData NOT_BREACHING

Shared CloudWatch alarm settings for failure alarms.

Applies to sum metrics (`Errors`, `Throttles`, opt-in counts, and log filters).
IteratorAge uses `period` / `evaluationPeriods` / `treatMissingData` from this
config, but its threshold comes from {@link PlatformMetricsOptions.iteratorAgeThreshold}.

---

##### `alarmIdentity`<sup>Optional</sup> <a name="alarmIdentity" id="lambda-failure-detector.LambdaFailureDetectorProps.property.alarmIdentity"></a>

```typescript
public readonly alarmIdentity: FailureAlarmIdentityOptions;
```

- *Type:* <a href="#lambda-failure-detector.FailureAlarmIdentityOptions">FailureAlarmIdentityOptions</a>
- *Default:* construct defaults

Per-alarm name and description overrides for platform and composite alarms.

---

##### `alarmNamePrefix`<sup>Optional</sup> <a name="alarmNamePrefix" id="lambda-failure-detector.LambdaFailureDetectorProps.property.alarmNamePrefix"></a>

```typescript
public readonly alarmNamePrefix: string;
```

- *Type:* string

Prefix used to name generated alarms as `{prefix}-{suffix}`.

Suffixes are `Errors`, `Throttles`, `DeadLetterErrors`,
`DestinationDeliveryFailures`, `IteratorAge`, each log filter `id`, and
`CompositeFailure`. Per-alarm `alarmName` overrides win over this prefix.
When omitted, CloudFormation auto-naming is kept.

---

##### `alarmTags`<sup>Optional</sup> <a name="alarmTags" id="lambda-failure-detector.LambdaFailureDetectorProps.property.alarmTags"></a>

```typescript
public readonly alarmTags: AlarmTag[];
```

- *Type:* <a href="#lambda-failure-detector.AlarmTag">AlarmTag</a>[]
- *Default:* no tags

Tags applied to every alarm created by this construct, including the composite alarm.

---

##### `createCompositeFailureAlarm`<sup>Optional</sup> <a name="createCompositeFailureAlarm" id="lambda-failure-detector.LambdaFailureDetectorProps.property.createCompositeFailureAlarm"></a>

```typescript
public readonly createCompositeFailureAlarm: boolean;
```

- *Type:* boolean
- *Default:* false

Create one composite alarm that fires when any child failure alarm is in ALARM.

Child alarms stay in place for diagnosis. When {@link LambdaFailureDetectorProps.topic}
is set, SNS actions attach to the composite alarm only.

---

##### `logFailureFilters`<sup>Optional</sup> <a name="logFailureFilters" id="lambda-failure-detector.LambdaFailureDetectorProps.property.logFailureFilters"></a>

```typescript
public readonly logFailureFilters: LogFailureFilter[];
```

- *Type:* <a href="#lambda-failure-detector.LogFailureFilter">LogFailureFilter</a>[]
- *Default:* no log-based alarms

Log-based failure filters.

Each entry creates a metric filter and alarm
on {@link LambdaFailureDetectorProps.logGroup}.

---

##### `logGroup`<sup>Optional</sup> <a name="logGroup" id="lambda-failure-detector.LambdaFailureDetectorProps.property.logGroup"></a>

```typescript
public readonly logGroup: ILogGroup;
```

- *Type:* aws-cdk-lib.aws_logs.ILogGroup

Log group read by {@link LambdaFailureDetectorProps.logFailureFilters}.

Required when `logFailureFilters` is non-empty. The construct does not
create a log group and does not set retention. Ignored when
`logFailureFilters` is omitted or empty.

---

##### `platformMetrics`<sup>Optional</sup> <a name="platformMetrics" id="lambda-failure-detector.LambdaFailureDetectorProps.property.platformMetrics"></a>

```typescript
public readonly platformMetrics: PlatformMetricsOptions;
```

- *Type:* <a href="#lambda-failure-detector.PlatformMetricsOptions">PlatformMetricsOptions</a>
- *Default:* no additional platform metric alarms

Opt-in platform metrics beyond the standard `Errors` and `Throttles` alarms.

---

##### `topic`<sup>Optional</sup> <a name="topic" id="lambda-failure-detector.LambdaFailureDetectorProps.property.topic"></a>

```typescript
public readonly topic: ITopic;
```

- *Type:* aws-cdk-lib.aws_sns.ITopic

SNS topic for alarm actions, including log failure filters.

When omitted, alarms are created without SNS actions.
The construct does not create a topic.
When {@link LambdaFailureDetectorProps.createCompositeFailureAlarm} is true,
the topic is attached to the composite alarm only.

---

### LogFailureAlarm <a name="LogFailureAlarm" id="lambda-failure-detector.LogFailureAlarm"></a>

Alarm created for one {@link LogFailureFilter}.

#### Initializer <a name="Initializer" id="lambda-failure-detector.LogFailureAlarm.Initializer"></a>

```typescript
import { LogFailureAlarm } from 'lambda-failure-detector'

const logFailureAlarm: LogFailureAlarm = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.LogFailureAlarm.property.alarm">alarm</a></code> | <code>aws-cdk-lib.aws_cloudwatch.Alarm</code> | Alarm on the log metric filter sum. |
| <code><a href="#lambda-failure-detector.LogFailureAlarm.property.id">id</a></code> | <code>string</code> | Same as {@link LogFailureFilter.id}. |

---

##### `alarm`<sup>Required</sup> <a name="alarm" id="lambda-failure-detector.LogFailureAlarm.property.alarm"></a>

```typescript
public readonly alarm: Alarm;
```

- *Type:* aws-cdk-lib.aws_cloudwatch.Alarm

Alarm on the log metric filter sum.

---

##### `id`<sup>Required</sup> <a name="id" id="lambda-failure-detector.LogFailureAlarm.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Same as {@link LogFailureFilter.id}.

---

### LogFailureFilter <a name="LogFailureFilter" id="lambda-failure-detector.LogFailureFilter"></a>

One log-based failure signal for {@link LambdaFailureDetector}.

Creates a CloudWatch Logs metric filter and an alarm on the resulting sum metric.

#### Initializer <a name="Initializer" id="lambda-failure-detector.LogFailureFilter.Initializer"></a>

```typescript
import { LogFailureFilter } from 'lambda-failure-detector'

const logFailureFilter: LogFailureFilter = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.filterPattern">filterPattern</a></code> | <code>aws-cdk-lib.aws_logs.IFilterPattern</code> | CloudWatch Logs filter pattern. |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.id">id</a></code> | <code>string</code> | Stable id used as the MetricFilter / Alarm construct id prefix (e.g. `InstanceStatusFailure` → `InstanceStatusFailureMetric`). |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.metricName">metricName</a></code> | <code>string</code> | Custom metric name for the metric filter. |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.metricNamespace">metricNamespace</a></code> | <code>string</code> | Custom metric namespace for the metric filter. |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.alarmDescription">alarmDescription</a></code> | <code>string</code> | CloudWatch alarm description for this filter. |
| <code><a href="#lambda-failure-detector.LogFailureFilter.property.alarmName">alarmName</a></code> | <code>string</code> | CloudWatch alarm name for this filter. |

---

##### `filterPattern`<sup>Required</sup> <a name="filterPattern" id="lambda-failure-detector.LogFailureFilter.property.filterPattern"></a>

```typescript
public readonly filterPattern: IFilterPattern;
```

- *Type:* aws-cdk-lib.aws_logs.IFilterPattern

CloudWatch Logs filter pattern.

Pass any {@link IFilterPattern}, including JSON field comparisons
from `FilterPattern`. The pattern is not wrapped again.

---

*Example*

```typescript
FilterPattern.literal('"ResourceWaitFailed"')
```


##### `id`<sup>Required</sup> <a name="id" id="lambda-failure-detector.LogFailureFilter.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Stable id used as the MetricFilter / Alarm construct id prefix (e.g. `InstanceStatusFailure` → `InstanceStatusFailureMetric`).

Must be unique among {@link LambdaFailureDetectorProps.logFailureFilters}.

---

##### `metricName`<sup>Required</sup> <a name="metricName" id="lambda-failure-detector.LogFailureFilter.property.metricName"></a>

```typescript
public readonly metricName: string;
```

- *Type:* string

Custom metric name for the metric filter.

---

##### `metricNamespace`<sup>Required</sup> <a name="metricNamespace" id="lambda-failure-detector.LogFailureFilter.property.metricNamespace"></a>

```typescript
public readonly metricNamespace: string;
```

- *Type:* string

Custom metric namespace for the metric filter.

---

##### `alarmDescription`<sup>Optional</sup> <a name="alarmDescription" id="lambda-failure-detector.LogFailureFilter.property.alarmDescription"></a>

```typescript
public readonly alarmDescription: string;
```

- *Type:* string

CloudWatch alarm description for this filter.

When omitted, the default includes the filter id, metric, and function name.

---

##### `alarmName`<sup>Optional</sup> <a name="alarmName" id="lambda-failure-detector.LogFailureFilter.property.alarmName"></a>

```typescript
public readonly alarmName: string;
```

- *Type:* string

CloudWatch alarm name for this filter.

When omitted, {@link LambdaFailureDetectorProps.alarmNamePrefix} is used
when set. Otherwise CloudFormation auto-naming is kept.

---

### PlatformMetricsOptions <a name="PlatformMetricsOptions" id="lambda-failure-detector.PlatformMetricsOptions"></a>

Opt-in platform metrics beyond the standard `Errors` and `Throttles` alarms.

`Errors` and `Throttles` are always created. Enable the flags below when the
function uses a dead-letter queue, on-failure destination, or stream source.

#### Initializer <a name="Initializer" id="lambda-failure-detector.PlatformMetricsOptions.Initializer"></a>

```typescript
import { PlatformMetricsOptions } from 'lambda-failure-detector'

const platformMetricsOptions: PlatformMetricsOptions = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#lambda-failure-detector.PlatformMetricsOptions.property.deadLetterErrors">deadLetterErrors</a></code> | <code>boolean</code> | Create an alarm on the `AWS/Lambda` `DeadLetterErrors` sum metric. |
| <code><a href="#lambda-failure-detector.PlatformMetricsOptions.property.destinationDeliveryFailures">destinationDeliveryFailures</a></code> | <code>boolean</code> | Create an alarm on the `AWS/Lambda` `DestinationDeliveryFailures` sum metric. |
| <code><a href="#lambda-failure-detector.PlatformMetricsOptions.property.iteratorAge">iteratorAge</a></code> | <code>boolean</code> | Create an alarm on the `AWS/Lambda` `IteratorAge` maximum metric. |
| <code><a href="#lambda-failure-detector.PlatformMetricsOptions.property.iteratorAgeThreshold">iteratorAgeThreshold</a></code> | <code>number</code> | Threshold in milliseconds for the IteratorAge alarm. |

---

##### `deadLetterErrors`<sup>Optional</sup> <a name="deadLetterErrors" id="lambda-failure-detector.PlatformMetricsOptions.property.deadLetterErrors"></a>

```typescript
public readonly deadLetterErrors: boolean;
```

- *Type:* boolean
- *Default:* false

Create an alarm on the `AWS/Lambda` `DeadLetterErrors` sum metric.

---

##### `destinationDeliveryFailures`<sup>Optional</sup> <a name="destinationDeliveryFailures" id="lambda-failure-detector.PlatformMetricsOptions.property.destinationDeliveryFailures"></a>

```typescript
public readonly destinationDeliveryFailures: boolean;
```

- *Type:* boolean
- *Default:* false

Create an alarm on the `AWS/Lambda` `DestinationDeliveryFailures` sum metric.

---

##### `iteratorAge`<sup>Optional</sup> <a name="iteratorAge" id="lambda-failure-detector.PlatformMetricsOptions.property.iteratorAge"></a>

```typescript
public readonly iteratorAge: boolean;
```

- *Type:* boolean
- *Default:* false

Create an alarm on the `AWS/Lambda` `IteratorAge` maximum metric.

Intended for functions with stream event sources (Kinesis, DynamoDB Streams).

---

##### `iteratorAgeThreshold`<sup>Optional</sup> <a name="iteratorAgeThreshold" id="lambda-failure-detector.PlatformMetricsOptions.property.iteratorAgeThreshold"></a>

```typescript
public readonly iteratorAgeThreshold: number;
```

- *Type:* number
- *Default:* 60000

Threshold in milliseconds for the IteratorAge alarm.

Used only when {@link PlatformMetricsOptions.iteratorAge} is true.
Shared {@link AlarmConfig.threshold} does not apply (that value is for sum counts).

---



