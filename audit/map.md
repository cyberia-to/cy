---
title: cy requirement map
tags: cy, audit
crystal-type: reference
crystal-domain: cyber
date: 2026-12-21
---
# the map — cases of cy to code and tests

one row per case of `specs/`. code and test are paths in cyb at `salvage/20260916-neuron-cell-p13` (commit `bd9421ca`), where the September code sits until it moves into `cy/rs`; `—` is a test still to write. proof is a receipt in this folder at a commit of cy; there is none yet, so every row is `open`. the vector `tests/vault/` is to be taken from the cyb test that holds the historical phrase and ciphertext. the branch is published at `cyberia-to/cyb` and its head is that commit; on 2026-12-21 every test named below was checked to exist there, from a clone of cyb and not from this repository, which holds no code and can prove nothing of its own until the first receipt.

| requirement | code | test | proof | state |
|---|---|---|---|---|
| CY-AGENT-1.1 | — | — | — | open |
| CY-AGENT-1.2 | — | — | — | open |
| CY-AGENT-2.1 | — | — | — | open |
| CY-AGENT-2.2 | — | — | — | open |
| CY-AGENT-3.1 | — | — | — | open |
| CY-AGENT-4.1 | — | — | — | open |
| CY-AGENT-4.2 | — | — | — | open |
| CY-AGENT-4.3 | — | — | — | open |
| CY-AGENT-5.1 | — | — | — | open |
| CY-AGENT-5.2 | — | — | — | open |
| CY-AGENT-5.3 | — | — | — | open |
| CY-AGENT-5.4 | — | — | — | open |
| CY-COM-1.1 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs unknown_commands_never_execute_path_program_or_open_graph` | — | open |
| CY-COM-1.2 | — | — | — | open |
| CY-COM-1.3 | — | — | — | open |
| CY-COM-1.4 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs help_and_registry_distinguish_runtime_from_robot_attachments_without_custody` | — | open |
| CY-COM-2.1 | `cli/src/main.rs` | `cli/tests/registry.rs empty_repl_can_manage_attachments_without_an_ambient_identity` | — | open |
| CY-COM-2.2 | `shell/src/worlds/com/mod.rs` | `shell/src/worlds/com/host_tests.rs submitted_without_identity_cannot_borrow_a_later_selection` | — | open |
| CY-COM-2.3 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs repl_survives_tool_failures_without_selected_neuron` | — | open |
| CY-COM-3.1 | — | — | — | open |
| CY-COM-3.2 | — | — | — | open |
| CY-COM-3.3 | `core/src/robot/host.rs` | — | — | open |
| CY-COM-4.1 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs runtime_dispatch_preserves_arguments_and_exit_status_without_opening_graph` | — | open |
| CY-COM-4.2 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs missing_unexecutable_and_signalled_tools_fail_with_distinct_codes` | — | open |
| CY-COM-4.3 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs registered_alias_and_success_status_are_preserved` | — | open |
| CY-COM-4.4 | — | — | — | open |
| CY-COM-5.1 | `cli/src/main.rs` | `cli/tests/tool_dispatch.rs install_runtime_builds_neuron_cli_and_links_actual_neuron_binary` | — | open |
| CY-COM-5.2 | `cli/src/main.rs` | — | — | open |
| CY-COM-5.3 | — | — | — | open |
| CY-NOW-1.1 | — | — | — | open |
| CY-NOW-1.2 | — | — | — | open |
| CY-NOW-1.3 | `shell/src/now.rs (cyb master)` | — | — | open |
| CY-NOW-1.4 | — | — | — | open |
| CY-NOW-2.1 | — | — | — | open |
| CY-NOW-2.2 | — | — | — | open |
| CY-NOW-2.3 | — | — | — | open |
| CY-NOW-3.1 | — | — | — | open |
| CY-NOW-3.2 | — | — | — | open |
| CY-VOICE-1.1 | `core/src/graph_session.rs` | `core/src/graph_session.rs links_chain_across_signals` | — | open |
| CY-VOICE-1.2 | — | — | — | open |
| CY-VOICE-2.1 | `core/src/robot/signal.rs` | `core/tests/robot_registry.rs canonical_signal_is_bound_to_selected_network_and_reconciles_from_native_history` | — | open |
| CY-VOICE-2.2 | `core/src/robot/signal.rs` | — | — | open |
| CY-VOICE-2.3 | — | — | — | open |
| CY-VOICE-3.1 | `core/src/robot/signal.rs` | `core/tests/robot_registry.rs canonical_signal_is_bound_to_selected_network_and_reconciles_from_native_history` | — | open |
| CY-VOICE-4.1 | `cli/src/main.rs` | `cli/tests/registry.rs historical_claim_does_not_grant_a_new_signal_author` | — | open |
| CY-VOICE-4.2 | — | — | — | open |
| CY-VOICE-5.1 | `core/src/graph_session.rs` | — | — | open |
| CY-NAME-1.1 | — | — | — | open |
| CY-NAME-1.2 | — | — | — | open |
| CY-NAME-1.3 | — | — | — | open |
| CY-NAME-1.4 | — | — | — | open |
| CY-NAME-2.1 | — | — | — | open |
| CY-NAME-2.2 | — | — | — | open |
| CY-NAME-2.3 | — | — | — | open |
| CY-NAME-3.1 | — | — | — | open |
| CY-MEM-1.1 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs native_and_neuron_publish_into_one_database_without_clobbering` | — | open |
| CY-MEM-1.2 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs native_and_neuron_publish_into_one_database_without_clobbering` | — | open |
| CY-MEM-2.1 | `core/src/graph_session.rs` | `core/src/graph_session.rs durable_survives_reopen` | — | open |
| CY-MEM-2.2 | `core/src/graph_session.rs` | — | — | open |
| CY-MEM-3.1 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs strict_legacy_import_preserves_source_multi_neuron_headers_and_rejects_damage` | — | open |
| CY-MEM-3.2 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs strict_legacy_import_preserves_source_multi_neuron_headers_and_rejects_damage` | — | open |
| CY-MEM-3.3 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs strict_legacy_import_preserves_source_multi_neuron_headers_and_rejects_damage` | — | open |
| CY-MEM-3.4 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs text_sidecar_moves_into_shared_database_and_retires_its_writer_path` | — | open |
| CY-MEM-4.1 | `core/src/graph_wire.rs` | `core/src/graph_session.rs frame_replicates_a_link_across_sessions` | — | open |
| CY-MEM-4.2 | `core/src/graph_session.rs` | `core/tests/graph_migration.rs signal_view_keeps_network_and_proof_and_reports_bad_batches` | — | open |
| CY-MEM-4.3 | `core/src/graph_wire.rs` | `core/tests/graph_migration.rs signal_view_keeps_network_and_proof_and_reports_bad_batches` | — | open |
| CY-MEM-4.4 | — | — | — | open |
| CY-MEM-5.1 | — | — | — | open |
| CY-MEM-5.2 | — | — | — | open |
| CY-MEM-5.3 | — | — | — | open |
| CY-LOG-1.1 | `shell/src/worlds/com/mod.rs` | — | — | open |
| CY-LOG-1.2 | — | — | — | open |
| CY-LOG-1.3 | — | — | — | open |
| CY-LOG-1.4 | — | — | — | open |
| CY-LOG-1.5 | — | — | — | open |
| CY-LOG-1.6 | — | — | — | open |
| CY-LOG-1.7 | — | — | — | open |
| CY-LOG-2.1 | — | — | — | open |
| CY-LOG-2.2 | — | — | — | open |
| CY-LOG-2.3 | — | — | — | open |
| CY-LOG-3.1 | — | — | — | open |
| CY-SIGMA-1.1 | — | — | — | open |
| CY-SIGMA-1.2 | — | — | — | open |
| CY-SIGMA-1.3 | `core/src/money.rs` | `core/src/money.rs open_balance_requires_grade4` | — | open |
| CY-SIGMA-2.1 | `core/src/money.rs` | `core/src/money.rs send_receive_multi_payee_finality` | — | open |
| CY-SIGMA-2.2 | `core/src/money.rs` | `core/src/money.rs pay_attaches_verifiable_proof` | — | open |
| CY-SIGMA-2.3 | — | — | — | open |
| CY-SIGMA-2.4 | `core/src/money.rs` | `core/src/money.rs double_spend_nullifier_rejected` | — | open |
| CY-SIGMA-2.5 | `cli/src/main.rs` | `cli/tests/registry.rs local_wallet_actions_keep_the_captured_network_and_deny_watch_only` | — | open |
| CY-SIGMA-3.1 | `core/src/private_notes.rs` | `core/src/private_notes.rs actual_private_spend_reopens_change_and_exact_receipt_without_repayment` | — | open |
| CY-SIGMA-3.2 | `core/src/private_notes.rs` | `core/src/private_notes.rs crash_before_prepare_after_prepare_and_after_payment_never_reexecutes_an_unknown_spend; core/src/money.rs failed_private_payment_preserves_note_without_minting_change` | — | open |
| CY-SIGMA-3.3 | `core/src/private_notes.rs` | `core/src/private_notes.rs malformed_duplicate_capacity_stale_snapshot_and_revocation_preserve_the_catalog` | — | open |
| CY-SIGMA-3.4 | `core/src/private_notes.rs` | `cli/tests/notes.rs private_cli_import_spend_reopen_and_revoked_access_use_original_custody` | — | open |
| CY-SIGMA-4.1 | `core/src/money.rs` | `core/tests/graph_migration.rs durable_wallet_credit_retry_conflict_and_overflow_are_atomic` | — | open |
| CY-SIGMA-5.1 | `core/src/money.rs` | `core/src/money.rs settle_receipt_mints_from_shapley, link_and_settle_auto_reward_after_link` | — | open |
| CY-SIGMA-5.2 | `core/src/money.rs` | `core/src/money.rs settle_reward_matures_after_depth` | — | open |
| CY-SIGMA-5.3 | — | — | — | open |
| CY-SIGMA-5.4 | — | — | — | open |
| CY-SIGMA-6.1 | `core/src/referral.rs (cyb master)` | `core/src/money.rs settle_splits_referral_cut_to_referrer (cyb master)` | — | open |
| CY-SIGMA-6.2 | — | — | — | open |
| CY-SIGMA-6.3 | `core/src/referral.rs (cyb master)` | `core/src/money.rs unwitnessed_referrer_earns_floor (cyb master)` | — | open |
| CY-SIGMA-6.4 | — | — | — | open |
| CY-SIGMA-6.5 | — | — | — | open |
| CY-SIGMA-7.1 | — | — | — | open |
| CY-SIGMA-7.2 | — | — | — | open |
| CY-SIGMA-7.3 | — | — | — | open |
| CY-SIGMA-7.4 | — | — | — | open |
| CY-SOMA-1.1 | `core/src/robot/agent.rs` | `core/tests/soma_host.rs same_host_and_reader_recover_task_without_creating_subject_or_reusing_new_selection` | — | open |
| CY-SOMA-1.2 | `cli/src/tasks.rs` | `cli/tests/tasks.rs process_commands_keep_task_receipts_read_only_views_controls_and_revoked_history` | — | open |
| CY-SOMA-1.3 | — | — | — | open |
| CY-SOMA-2.1 | `cli/src/tasks.rs` | — (soma agent/tests/tasks.rs on soma land/kernel) | — | open |
| CY-SOMA-2.2 | `cli/src/tasks.rs` | — | — | open |
| CY-SOMA-3.1 | `cli/src/tasks.rs` | `cli/tests/tasks.rs process_commands_keep_task_receipts_read_only_views_controls_and_revoked_history` | — | open |
| CY-SOMA-3.2 | — | — | — | open |
| CY-SOMA-4.1 | `core/src/robot/agent.rs` | `core/tests/soma_host.rs same_host_and_reader_recover_task_without_creating_subject_or_reusing_new_selection` | — | open |
| CY-SOMA-5.1 | `core/src/robot/agent.rs` | `core/tests/soma_host.rs same_host_and_reader_recover_task_without_creating_subject_or_reusing_new_selection` | — | open |
| CY-SOMA-5.2 | — | — (soma agent adapters on soma land/kernel) | — | open |
| CY-SOMA-6.1 | `shell/src/worlds/soma_bridge/host.rs` | — | — | open |
| CY-SOMA-6.2 | `shell/src/worlds/soma_bridge/host.rs` | — | — | open |
| CY-SOMA-7.1 | — | — | — | open |
| CY-SOMA-7.2 | — | — | — | open |
| CY-SOMA-7.3 | — | — | — | open |
| CY-SOMA-8.1 | — | — | — | open |
| CY-SOMA-8.2 | — | — | — | open |
| CY-PLAN-1.1 | — | — (soma agent schedules on soma land/kernel) | — | open |
| CY-PLAN-1.2 | — | — | — | open |
| CY-PLAN-1.3 | — | — | — | open |
| CY-SOUL-1.1 | `core/src/robot.rs` | `core/tests/robot_registry.rs attachments_selection_and_history_survive_restart_without_a_robot_key` | — | open |
| CY-SOUL-1.2 | `core/src/robot/host.rs` | `cli/tests/registry.rs empty_repl_can_manage_attachments_without_an_ambient_identity` | — | open |
| CY-SOUL-2.1 | — | — | — | open |
| CY-SOUL-2.2 | `core/src/robot.rs` | `core/tests/robot_registry.rs attachments_selection_and_history_survive_restart_without_a_robot_key` | — | open |
| CY-SOUL-2.3 | — | — | — | open |
| CY-SOUL-2.4 | — | — | — | open |
| CY-SOUL-3.1 | `core/src/robot.rs` | `cli/tests/registry.rs headless_attachments_drive_signed_authorship_and_watch_only_views_need_no_key` | — | open |
| CY-SOUL-3.2 | — | — | — | open |
| CY-SOUL-4.1 | `core/src/robot.rs` | `core/tests/native_outbox.rs exact_retransmission_is_scoped_and_never_grants_generic_or_revoked_work` | — | open |
| CY-SOUL-4.2 | `core/src/robot.rs` | — | — | open |
| CY-SOUL-4.3 | — | — | — | open |
| CY-SOUL-5.1 | — | — | — | open |
| CY-SOUL-5.2 | — | — | — | open |
| CY-SOUL-6.1 | `core/src/robot/host.rs` | `core/tests/robot_registry.rs legacy_name_import_is_once_only_and_foreign_or_forged_control_fails` | — | open |
| CY-SOUL-6.2 | `core/src/robot/host.rs` | `cli/tests/registry.rs legacy_bootstrap_preserves_preseeded_selection_and_invalid_device_creates_no_key` | — | open |
| CY-SOUL-6.3 | `core/src/robot/custody.rs` | `cli/tests/identity.rs help_and_explicit_creation_do_not_replace_missing_or_invalid_keys` | — | open |
| CY-SOUL-7.1 | — | — | — | open |
| CY-SOUL-7.2 | — | — | — | open |
| CY-SOUL-7.3 | — | — | — | open |
| CY-SOUL-8.1 | — | — | — | open |
| CY-SOUL-8.2 | `core/src/robot/codec.rs` | `core/tests/robot_registry.rs legacy_name_import_is_once_only_and_foreign_or_forged_control_fails` | — | open |
| CY-SOUL-8.3 | — | — | — | open |
| CY-WARD-1.1 | `core/src/robot/dispatch.rs` | `core/tests/robot_registry.rs attachments_selection_and_history_survive_restart_without_a_robot_key` | — | open |
| CY-WARD-1.2 | `core/src/robot/dispatch.rs` | `core/tests/robot_registry.rs attachments_selection_and_history_survive_restart_without_a_robot_key` | — | open |
| CY-WARD-1.3 | `core/src/robot/dispatch.rs` | `core/tests/robot_registry.rs current_grants_serialize_revocation_and_only_one_racer_dispatches` | — | open |
| CY-WARD-2.1 | `core/src/robot/dispatch.rs` | `core/tests/robot_registry.rs crash_after_claim_reopens_unknown_and_cannot_reexecute` | — | open |
| CY-WARD-2.2 | `core/src/robot/signal.rs` | `core/tests/robot_registry.rs canonical_signal_is_bound_to_selected_network_and_reconciles_from_native_history` | — | open |
| CY-WARD-3.1 | `core/src/robot/dispatch.rs` | `core/tests/native_outbox.rs lost_result_restarts_and_revocation_allows_only_exact_read_only_resolution` | — | open |
| CY-WARD-3.2 | `core/src/robot/remote.rs` | `core/tests/native_outbox.rs lost_result_restarts_and_revocation_allows_only_exact_read_only_resolution` | — | open |
| CY-WARD-3.3 | `core/src/robot/dispatch.rs` | `core/tests/robot_registry.rs current_grants_serialize_revocation_and_only_one_racer_dispatches` | — | open |
| CY-WARD-4.1 | `core/src/robot/runtime.rs` | `core/tests/runtime_authority.rs runtime_and_worker_use_the_actual_robot_binding_through_selection_revoke_and_restart` | — | open |
| CY-WARD-4.2 | `core/src/robot/runtime.rs` | `core/tests/runtime_authority.rs runtime_and_worker_use_the_actual_robot_binding_through_selection_revoke_and_restart` | — | open |
| CY-WARD-5.1 | `core/src/robot/dispatch.rs` | — | — | open |
| CY-WARD-6.1 | — | — | — | open |
| CY-WARD-6.2 | — | — | — | open |
| CY-WARD-6.3 | — | — | — | open |
| CY-WARD-6.4 | — | — | — | open |
| CY-WARD-6.5 | — | — | — | open |
| CY-WARD-7.1 | `shell/src/worlds/com/mod.rs` | `shell/src/worlds/com/host_tests.rs actual_shell_worker_keeps_capture_and_receipt_after_selection_and_revocation` | — | open |
| CY-WARD-7.2 | `shell/src/worlds/com/mod.rs` | `shell/src/worlds/com/host_tests.rs actual_shell_worker_keeps_capture_and_receipt_after_selection_and_revocation` | — | open |
| CY-WARD-7.3 | `shell/src/worlds/com/mod.rs` | `shell/src/worlds/com/host_tests.rs shell_transcript_omission_is_explicit_and_keeps_complete_frames` | — | open |
| CY-STATE-1.1 | — | — | — | open |
| CY-STATE-1.2 | — | — | — | open |
| CY-STATE-1.3 | — | — | — | open |
| CY-STATE-2.1 | — | — | — | open |
| CY-STATE-3.1 | — | — | — | open |
| CY-VAULT-1.1 | `core/src/robot/custody.rs` | `cli/tests/identity.rs help_and_explicit_creation_do_not_replace_missing_or_invalid_keys` | — | open |
| CY-VAULT-1.2 | `core/src/robot/custody.rs` | `core/src/robot/custody.rs exclusive_creation_and_invalid_reads_never_replace_existing_custody` | — | open |
| CY-VAULT-1.3 | — | — | — | open |
| CY-VAULT-2.1 | `core/src/robot/custody.rs` | — | — | open |
| CY-VAULT-2.2 | — | — (the spell file comes from cyb master) | — | open |
| CY-VAULT-3.1 | `core/src/robot/dispatch.rs` | — | — | open |
| CY-VAULT-3.2 | `core/src/private_vault.rs` | `cli/tests/notes.rs private_cli_import_spend_reopen_and_revoked_access_use_original_custody` | — | open |
| CY-VAULT-3.3 | `core/src/private_vault.rs` | `core/src/private_vault.rs historical_mnemonic_derivation_and_v1_cipher_bytes_still_open` | — | open |
| CY-VAULT-3.4 | `core/src/private_vault.rs` | `core/src/private_vault.rs subject_key_and_content_bounds_are_checked_without_empty_fallback` | — | open |
| CY-VAULT-4.1 | `shell/src/worlds/vault/mod.rs` | — | — | open |
| CY-VAULT-4.2 | `core/src/private_vault.rs` | `core/src/private_vault.rs subject_key_and_content_bounds_are_checked_without_empty_fallback` | — | open |
| CY-VAULT-5.1 | `core/src/private_vault.rs` | `core/src/private_vault.rs legacy_ciphertext_is_retained_and_cas_conflicts_cannot_erase_private_state` | — | open |
| CY-VAULT-5.2 | `core/src/private_vault.rs` | — | — | open |
| CY-VAULT-6.1 | — | — | — | open |
| CY-VAULT-6.2 | — | — | — | open |
| CY-VAULT-6.3 | — | — | — | open |
| CY-VAULT-6.4 | — | — | — | open |
| CY-VAULT-7.1 | `shell/src/worlds/vault/store.rs` | — | — | open |
| CY-VAULT-7.2 | — | — | — | open |
| CY-BODY-1.1 | `shell/src/worlds/body/telemetry.rs (cyb master)` | — | — | open |
| CY-BODY-1.2 | `shell/src/worlds/body/telemetry.rs (cyb master)` | — | — | open |
| CY-BODY-2.1 | `shell/src/worlds/body/prover.rs (cyb master)` | — | — | open |
| CY-BODY-2.2 | — | — | — | open |
| CY-BODY-2.3 | `shell/src/worlds/body/prover.rs (cyb master)` | — | — | open |
| CY-BODY-3.1 | `shell/src/worlds/body/prover.rs (cyb master)` | — | — | open |
| CY-BODY-4.1 | `shell/src/worlds/body/seer.rs (cyb master)` | — | — | open |
| CY-BODY-4.2 | — | — | — | open |
| CY-SENSE-1.1 | `shell/src/worlds/body/networks/config.rs` | `shell/src/worlds/body/networks/config.rs legacy_entries_remain_read_only_and_explicit_pins_round_trip` | — | open |
| CY-SENSE-1.2 | `shell/src/worlds/body/networks/native.rs` | `shell/src/worlds/body/networks/native/tests.rs two_networks_real_http_relay_mirror_pay_and_restart_preserve_whole_actions` | — | open |
| CY-SENSE-2.1 | `core/src/robot/remote.rs` | `core/tests/native_outbox.rs lost_result_restarts_and_revocation_allows_only_exact_read_only_resolution` | — | open |
| CY-SENSE-2.2 | `core/src/robot/remote.rs` | `core/tests/native_outbox.rs exact_retransmission_is_scoped_and_never_grants_generic_or_revoked_work` | — | open |
| CY-SENSE-2.3 | `core/src/robot/remote.rs` | `core/tests/native_outbox.rs exact_retransmission_is_scoped_and_never_grants_generic_or_revoked_work` | — | open |
| CY-SENSE-2.4 | `core/src/robot/remote/journal.rs` | `core/tests/native_outbox.rs payment_and_linking_share_one_sequence_and_wrong_receipts_cannot_advance_it` | — | open |
| CY-SENSE-2.5 | `core/src/robot/remote/journal.rs` | `core/tests/native_outbox.rs payment_and_linking_share_one_sequence_and_wrong_receipts_cannot_advance_it` | — | open |
| CY-SENSE-3.1 | `core/src/robot/remote/journal.rs` | `core/tests/native_outbox.rs legacy_marks_are_retained_without_manufacturing_delivery_receipts` | — | open |
| CY-SENSE-4.1 | `core/src/native_mirror.rs` | `core/tests/native_mirror.rs full_history_preserves_signal_proof_and_payment_without_executing_host_credit` | — | open |
| CY-SENSE-4.2 | `core/src/native_mirror.rs` | `core/tests/native_mirror.rs malformed_tail_is_rejected_before_any_prefix_and_networks_have_independent_cursors` | — | open |
| CY-SENSE-4.3 | `core/src/native_mirror.rs` | `core/tests/native_mirror.rs full_history_preserves_signal_proof_and_payment_without_executing_host_credit` | — | open |
| CY-SENSE-5.1 | `shell/src/worlds/body/networks.rs (cyb master)` | — | — | open |
| CY-SENSE-5.2 | — | — | — | open |
| CY-SENSE-5.3 | — | — | — | open |
| CY-SENSE-5.4 | `shell/src/worlds/body/networks.rs (cyb master)` | — | — | open |
| CY-SENSE-6.1 | `crates/cyb/src/wire.rs` | — | — | open |
| CY-SENSE-6.2 | `crates/cyb/src/wire.rs` | — | — | open |
| CY-SENSE-6.3 | `crates/cyb/src/wire.rs` | — | — | open |
| CY-SENSE-7.1 | `core/src/sense.rs` | `core/src/sense.rs maps_transfer_in_and_reward` | — | open |
| CY-SENSE-7.2 | — | — | — | open |
| CY-SENSE-7.3 | — | — | — | open |
| CY-SENSE-8.1 | `shell/src/worlds/sigma/chain.rs` | — | — | open |

222 rows; 81 name a test on the salvage branch, 6 more point at a test in soma or on cyb master, and the remaining 135 are tests to write. counted from the table above on 2026-12-22. code marked `cyb master` is on cyb's default branch, not on the salvage branch. where the specs differ from the September code: [september](september.md).
