# Scheduler
[Scheduler](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/task/lifecycle/Scheduler.java)
is a first-party module of Odyssey which handles the regular calling of tasks.

## Task
[Tasks](https://github.com/themrsung/Odyssey/blob/master/OdysseyCore/src/main/java/civitas/celestis/task/Task.java)
are used to tell the scheduler to execute a certain action every specified interval.

Tasks can either be implemented to a discrete class, or be declared as an anonymous class.

    // Recommended for complex tasks
    public class MyTask implements Task {
        public void execute(@Nonnull Duration delta) {
            // Convert delta to seconds
            final double seconds = delta.getMillis() / 1000d;

            System.out.println("This task took " + seconds + "seconds to execute.");
        }

        @Override
        @Nonnull
        public Duration getInterval() {
            return Duration.standardSeconds(1); // See joda-time's documentation for more information about Duration
        }
    }

    // If you want to unregister your task later, store a pointer to your task object
    Odyssey.getScheduler().registerTask(new MyTask());

Using an anonymous class looks like this.

    Odyssey.getScheduler().registerTask(new Task() {
        public void execute(@Nonnull Duration delta) {
            // Do stuff
        }

        @Override
        @Nonnull
        public Duration getInterval() {
            return Duration.standardSeconds(1);
        }
    });

If you don't specify an interval, the task will be executed every single loop.
In this case, lambda declaration can be used instead of declaring an anonymous class.

    Odyssey.getScheduler().registerTask(delta -> System.out.println("This task took " + delta.getMillis() + "ms to execute."));

## Scheduling
Tasks are distributed evenly when registered using `Scheduler#registerTask(Task)`.
The number of scheduler cores varies from version to version, so check your version's source code for the exact number of cores.
The current version's scheduler has 8 scheduler cores running asynchronously.

If you need a collection of tasks to be executed synchronously, this can be enforced by performing bulk registration.
Both `Scheduler#registerTasks(Task...)` and `Scheduler#registerTasks(List<Task>)` will register all given tasks to a single thread.

Note that scheduling too many tasks to a single core may cause the core to slow down.

## Manual start/stop
If you need to manually control the scheduler, call `Scheduler#start()` or `Scheduler#stop()` to force the scheduler to start/stop.

    Odyssey.getScheduler().start(); // Force starts the scheduler
    Odyssey.getScheduler().stop(); // Force stops the scheduler

Even in the case of a force stop, it will not terminate the thread immediately unless the JVM is forcefully stopped.
The thread will be terminated when the current loop has finished.