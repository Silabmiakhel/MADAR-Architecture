# قرارداد توقف
CancellationDecision: Continue, DetachSubscriber, PauseAndCheckpoint, CooperativeCancel, MandatoryTermination.
CancellationState: NotRequested, Requested, Acknowledged, Stopping, Terminated, Failed.
Task DNA extension: task_id, active_subscribers, required_dependencies, independent_objectives, cancellation_state, cancellation_reason, cancellation_policy_version, estimated_remaining_cost_us, checkpoint_id, resource_lease_id, execution_terminated, resources_released. بدون DB مستقل. عضویت و انتقال وضعیت اتمیک؛ شمارنده صرفاً نمایه سریع.