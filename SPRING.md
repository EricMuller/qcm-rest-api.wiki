


# TASKEXECUTOR

REF https://github.com/spring-projects/spring-security/issues/6856#issuecomment-1003080402

As info for others who stumble on this issue, there are several options to solve this:

1. Using spring security Concurrency Support: DelegatingSecurityContextRunnable

  @Bean
  public ThreadPoolTaskExecutor threadPoolTaskExecutor() {
	ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
	executor.setCorePoolSize(10);
	executor.setMaxPoolSize(100);
	executor.setQueueCapacity(50);
	executor.setThreadNamePrefix("async-");
	executor.setTaskDecorator(runnable -> new DelegatingSecurityContextRunnable(runnable));
	return executor;
  }
Or if you want the async task to survive a change in the original session (like a logout), a slight different implementation (see comment of jukkasi) is needed of DelegatingSecurityContextRunnable.

2. Using spring security Concurrency Support: DelegatingSecurityContextAsyncTaskExecutor

  @Bean
  public ThreadPoolTaskExecutor threadPoolTaskExecutor() {
	ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
	executor.setCorePoolSize(10);
	executor.setMaxPoolSize(100);
	executor.setQueueCapacity(50);
	executor.setThreadNamePrefix("async-");
	return executor;
  }

  @Bean
  public DelegatingSecurityContextAsyncTaskExecutor taskExecutor(ThreadPoolTaskExecutor delegate) {
     return new DelegatingSecurityContextAsyncTaskExecutor(delegate);
  }
3. using MODE_INHERITABLETHREADLOCAL in combination with non-pooled task executor. For example SimpleAsyncTaskExecutor.

Are these methods safe to use in a production application. security context will get cleared if left that thread? pls reply