##### [Home](https://github.com/zhuimeng93/GitNote/wiki/Home)

----------------------------------------------------------

# [FireWorkflow]()
#### 组成部分：
1. 模型（规定流程定义文件的各个元素及其相互作用关系）：org.fireflow.model
 - 流程(Workflow)
 - 活动(Activity)
 - 转移(Transition)
 - 循环(Loop)
 - 开始节点(StartNode)
 - 结束节点(EndNode)
 - 同步器(Synchronizer)
2. 引擎（读取流程定义文件并解释执行）：org.fireflow.engine
 - 流程实例(ProcessInstance)
 - 任务实例(TaskInstance)
 - 工作项(WorkItem)
 - 事件(Event)
3. 设计器（包含模拟器）
4. 流程管理工具

[=======================================================================]


#### Workflow Process模型
组成元素:
1. 代表业务逻辑元素
 - FormTask
 - ToolTask
 - SubflowTask
2. 代表工作流逻辑的元素
 - StartNode
 - Activity
 - Synchronizer
 - EndNode
 - Transition
 - Loop
3. 流程数据项
 - DataField

> 工作流逻辑是由节点（Node）和边(Edge)构成;
>> 节点：
>> Activity是一种节点类型
>> Synchronizer是另一种节点类型
>> StartNode、EndNode是两张特殊的Synchronizer
>
>> 边：
>> 一种是转移（Transition）
>> 另一种是循环(Loop)

注：
工作流引擎通过Activity实例启动其中的Task实例；
Synchronizer节点代表工作流引擎的计算活动，在Synchronizer中需要处理顺序、分支、汇聚、循环等等逻辑；
一个Activity可以对应多个Task。

##### Workflow模型各元素的详细属性
1. 通用属性

| 属性名称   | 属性说明             |
| :----------: | -----------|
| ID        | 元素ID。不可编辑，有设计器自动生成 |
| Name      | 元素名称|
| Display Name| 元素的显示名称|
| Description | 元素描述|
| Extend Attribute | 扩展属性，是一个key-value组成的Map |

[=======================================================================]



#### Engine设计与扩展
##### Engine总体结构
Fire Workflow将引擎功能分解成很多的Service,Service都挂接在Engine的总线org.fireflow.engine.RuntimeContext上。
- **IWorkFlowSession**
  Engine API入口，可以通过它创建IProcessInstance,获得相应的ITaskInstance、IWorkItem等等对象；
  FireWorkflow缺省情况下通过Spring将各种Service组装到RuntimeContext,将Spring配置文件FireflowContext.xml引入系统。
  ```java
  RuntimeContext rc = mySpringBeanFactory.getBean("runtimeContext");
  IWorkFlowSession = workSession = rc.getWorkflowSession();
  ```

- **KernelManager**
  内核管理器，实际上是“工作流逻辑网”的执行机。
  内核管理器的职责是根据流程定义文件创建和维护工作流逻辑网实例INetInstance。

- **IPersistenceService**
  存储服务。框架缺省使用Hibernate进行数据库存取。可重新实现该类，修改FireflowContext.xml配置，将存储服务实现类注入到RuntimeContext。

- **IDefinitionService**
  流程定义服务。该服务根据流程ID和版本号获得流程定义对象WorkflowDefinition。从该对象中可以获得WorkflowProcess，即真正的流程定义。
  框架默认有两种流程定义服务实现：


  | 实现类 | 解释 |
  | :-----:| ----------|
  |org.fireflow.engine.difinition.DefinitionService4FileSystem| 该实现类从文件系统获取流程定义对象，DefinitionService4FileSystem忽略流程的版本，直接读取当前的流程定义文件。推荐开发阶段使用。|
  |org.fireflow.engine.difinition.DefinitionService4DBMS| 该实现类从数据库表中获得流程定义文件。因为表中保存了流程的版本号，因此此类在产品真正运行时使用。|
  注：在FireflowContext.xml修改相关配置即可实现两个类的切换。

- **ICanlendarService**
  日历服务。日历服务获取系统时间和计算TaskInstance的ExpiredDate。缺省返回`new Date()`,只考虑了周六、日为节假日的情况。可扩展此类获取数据库时间作为系统时间，增加节假日配置。

- **IConditionResolver**
  转移条件解析器。用于计算转移条件中的EL表达式的值。

- **ITaskInstanceManager**
  任务管理器，负责创建任务实例，缺省实现BasicTaskInstanceManager。

- **IBeanFactory**
  该服务负责创建各种JavaBean,1.0框架缺省实现是Spring IOC容器

------------------------------------------------------------------------

##### Engine API对象
> **IProcessInstance是流程实例，包含多个任务实例ITaskInstance,每个任务实例可以包含0个或多个IWorkItem.**

- **IProcessInstance**
  流程被创建后生成以一个流程实例对象，存储在 ***_ProcessInstance表中。一般情况下一个流程实例代表一单具体的业务。
  实例活动状态：
  - 活动状态（Alive States）
    * Initialized
    * Running    <-   **`IProcessInstance.run()`**
  - 死亡状态（Dead States）
    * Canceled    <-   **`IProcessInstance.abort()`**
    * Completed    <-   **[没有活动的Token]**
- **ITaskInstance**
  当流程实例流转到某个Activity时，为Activity中的每个Task创建相应的TaskInstance，然后运行这些新创建的TaskInstance，最后结束TaskInstance。TaskInstance存储在 ***_TaskInstance表中。
  实例活动状态：同上
- **IWorkItem**
  TaskInstance实例的工作项。
  实例活动状态：同上

| 状态 | 状态码 |
| :--: | :----:|
| Initialized | 0 |
| Running | 1 |
| Canceled | 9 |
| Completed | 7 |
------------------------------------------------------------------------

##### WorkflowSession
- 作用：
  * 获取工作流API对象的入口。（类似于JDBC中的connection）
  * 作为一次完整的流程操作的共享信息的总线
- 非线程安全
  WorkflowSession对象是轻量级、有状态，而且是线程不安全的对象，所以不能在线程间共享。
- WorkflowSession会保存在API对象中
  系统中尽量使用
  `workflowSession.completeWorkItem(workItem.getId());`
  使用`workItem.complete();`会使用workItem中保存的`workflowSession`
------------------------------------------------------------------------

##### TaskInstanceManager
- 作用
  TaskInstanceManager负责TaskInstance的创建、运行和结束。
- 3个TaskInstance生命周期接口
  * ITaskInstanceCtrator
  * ITaskInstanceRunnner
  * ITaskInstanceCompletionEvaluator
------------------------------------------------------------------------

##### BeanFactory Service

Beanfactory缺省实现是`org.fireflow.engine.beanfactory.SpringBeanFactory`,以**Spring ioc**容器作为`BeanFactory`。

------------------------------------------------------------------------

##### PersistenceService
PersistenceService统一负责引擎运行过程中各种实例对象的存取工作，其地位相当于DAO。缺省实现采用的是Hibernate

------------------------------------------------------------------------

##### CalendarService
 一般情况下只需要扩展`isBusinessDay（Date d）`和`getSysDate()`两个方法。
 `dateAfter`方法在计算时，如果duration指定的是工作时间，则会自动将非工作日过滤掉。
 
------------------------------------------------------------------------

##### DefinitionService
缺省两种实现：
  * 生产环境：org.fireflow.engine.definition.DefinitionService4DBMS
  * 开发调试环境：org.fireflow.engine.definition.DefinitionService4FileSystem
两种流程定义通过配置spring文件FireflowContext.xml进行切换，只需设置RuntimeContext的definitionService引用正确的DefinitionServiceBean即可。

------------------------------------------------------------------------

##### ConditionResolver
用来计算转移条件表达式的值
缺省实现采用Apache commons的Java Expression Language(JEXL)。

------------------------------------------------------------------------


#### 表
![](http://ohjnt5n4m.bkt.clouddn.com/123456.png)

------------------------------------------------------------------------

#### table_struture
![](http://ohjnt5n4m.bkt.clouddn.com/table_struture.png)

------------------------------------------------------------------------

#### workflowdef
![](http://ohjnt5n4m.bkt.clouddn.com/workflowdef.png)

------------------------------------------------------------------------

#### Processinstance
![](http://ohjnt5n4m.bkt.clouddn.com/Processinstance.png)

------------------------------------------------------------------------

#### procinst_var
![](http://ohjnt5n4m.bkt.clouddn.com/procinst_var.png)

------------------------------------------------------------------------

#### taskinstance
![](http://ohjnt5n4m.bkt.clouddn.com/taskinstance.png)

------------------------------------------------------------------------

#### workitem
![](http://ohjnt5n4m.bkt.clouddn.com/workitem.png)

------------------------------------------------------------------------













































