We provide several different API's. Each API has its own ID. When running witness_node, initially two API's are available:
* API 0: provides read-only access to the database
* API 1 is used to login and gain access to additional, restricted API's.

Here is an example using wscat package from npm for websockets and a local node listening on port 8090:

<pre><code>$ npm install -g wscat
$ wscat -c ws://127.0.0.1:8090
> {"id":1, "method":"call", "params":[0,"get_accounts",[["1.2.0"]]]}
< {"id":1,"result":[{"id":"1.2.0","annotations":[],"membership_expiration_date":"1969-12-31T23:59:59","registrar":"1.2.0","referrer":"1.2.0","lifetime_referrer":"1.2.0","network_fee_percentage":2000,"lifetime_referrer_fee_percentage":8000,"referrer_rewards_percentage":0,"name":"committee-account","owner":{"weight_threshold":1,"account_auths":[],"key_auths":[],"address_auths":[]},"active":{"weight_threshold":6,"account_auths":[["1.2.5",1],["1.2.6",1],["1.2.7",1],["1.2.8",1],["1.2.9",1],["1.2.10",1],["1.2.11",1],["1.2.12",1],["1.2.13",1],["1.2.14",1]],"key_auths":[],"address_auths":[]},"options":{"memo_key":"GPH1111111111111111111111111111111114T1Anm","voting_account":"1.2.0","num_witness":0,"num_committee":0,"votes":[],"extensions":[]},"statistics":"2.7.0","whitelisting_accounts":[],"blacklisting_accounts":[]}]}</code></pre>
We can do the same thing using an HTTP client such as curl for API's which do not require login or other session state:

<pre><code>$ curl --data '{"jsonrpc": "2.0", "method": "call", "params": [0, "get_accounts", [["1.2.0"]]], "id": 1}' http://127.0.0.1:8090/rpc
{"id":1,"result":[{"id":"1.2.0","annotations":[],"membership_expiration_date":"1969-12-31T23:59:59","registrar":"1.2.0","referrer":"1.2.0","lifetime_referrer":"1.2.0","network_fee_percentage":2000,"lifetime_referrer_fee_percentage":8000,"referrer_rewards_percentage":0,"name":"committee-account","owner":{"weight_threshold":1,"account_auths":[],"key_auths":[],"address_auths":[]},"active":{"weight_threshold":6,"account_auths":[["1.2.5",1],["1.2.6",1],["1.2.7",1],["1.2.8",1],["1.2.9",1],["1.2.10",1],["1.2.11",1],["1.2.12",1],["1.2.13",1],["1.2.14",1]],"key_auths":[],"address_auths":[]},"options":{"memo_key":"GPH1111111111111111111111111111111114T1Anm","voting_account":"1.2.0","num_witness":0,"num_committee":0,"votes":[],"extensions":[]},"statistics":"2.7.0","whitelisting_accounts":[],"blacklisting_accounts":[]}]}</code></pre>
API 0 is accessible using regular JSON-RPC:

<pre><code>$ curl --data '{"jsonrpc": "2.0", "method": "get_accounts", "params": [["1.2.0"]], "id": 1}' http://127.0.0.1:8090/rpc</code></pre>

There is a public node available at https://api.tusc.network:8443/rpc if you don't have a local node running.

Since restricted APIs require login, they are only accessible over the websocket RPC. However, to monitor incoming deposits, we only need API 0.

API 0 methods:
* cancel_all_subscriptions
* get_account_balances
* get_account_by_name
* get_account_count
* get_account_id_from_string
* get_account_references
* get_accounts
* get_all_workers
* get_asset_count
* get_asset_id_from_string
* get_assets
* get_balance_objects
* get_blinded_balances
* get_block
* get_block_header
* get_block_header_batch
* get_chain_id
* get_chain_properties
* get_committee_count
* get_committee_member_by_account
* get_committee_members
* get_config
* get_dynamic_global_properties
* get_full_accounts
* get_global_properties
* get_htlc
* get_htlc_by_from
* get_htlc_by_to
* get_key_references
* get_named_account_balances
* get_objects
* get_potential_address_signatures
* get_potential_signatures
* get_proposed_transactions
* get_recent_transaction_by_id
* get_required_fees
* get_required_signatures
* get_transaction
* get_transaction_hex
* get_transaction_hex_without_sig
* get_vested_balances
* get_vesting_balances
* get_withdraw_permissions_by_giver
* get_withdraw_permissions_by_recipient
* get_witness_by_account
* get_witness_count
* get_witnesses
* get_worker_count
* get_workers_by_account
* is_public_key_registered
* list_assets
* lookup_account_names
* lookup_accounts
* lookup_asset_symbols
* lookup_committee_member_accounts
* lookup_vote_ids
* lookup_witness_accounts
* set_block_applied_callback
* set_pending_transaction_callback
* set_subscribe_callback
* validate_transaction
* verify_account_authority
* verify_authority

Example:
<pre><code>$ curl --data '{"jsonrpc": "2.0", "method": "call", "params": [0, "get_accounts", [["tuscbot"]]], "id": 1}' https://api.tusc.network:8443/rpc
{"id":1,"jsonrpc":"2.0","result":[{"id":"1.2.0","membership_expiration_date":"2106-02-07T06:28:15","registrar":"1.2.0","referrer":"1.2.0","lifetime_referrer":"1.2.0","network_fee_percentage":1000,"lifetime_referrer_fee_percentage":1000,"marketing_partner_fee_percentage":4000,"charity_fee_percentage":1000,"referrer_rewards_percentage":0,"name":"committee-account","owner":{"weight_threshold":1,"account_auths":[],"key_auths":[],"address_auths":[]},"active":{"weight_threshold":286716,"account_auths":[["1.2.19",55971],["1.2.22",55005],["1.2.62",55551],["1.2.66",19795],["1.2.75",56989],["1.2.142",55005],["1.2.157",50330],["1.2.313",60141],["1.2.323",54997],["1.2.362",48444],["1.2.413",61202]],"key_auths":[],"address_auths":[]},"options":{"memo_key":"TUSC1111111111111111111111111111111114T1Anm","voting_account":"1.2.5","num_witness":0,"num_committee":0,"votes":[],"extensions":[]},"statistics":"2.5.0","whitelisting_accounts":[],"blacklisting_accounts":[],"whitelisted_accounts":[],"blacklisted_accounts":[],"owner_special_authority":[0,{}],"active_special_authority":[0,{}],"top_n_control_flags":0}]}</code></pre>

History API methods
* get_account_history
* get_account_history_by_operations
* get_account_history_operations
* get_relative_account_history

Example
<pre><code>$ curl --data '{"jsonrpc": "2.0", "method": "call", "params": ["history", "get_account_history", ["1.2.0","1.8.0",100,"1.8.0"]], "id": 1}' https://api.tusc.network:8443/rpc
{"id":1,"jsonrpc":"2.0","result":[{"id":"1.8.1931","op":[19,{"fee":{"amount":2000000,"asset_id":"1.3.0"},"new_parameters":{"current_fees":{"parameters":[[0,{"fee":5000000,"price_per_kbyte":100000}],[1,{"basic_fee":27000000,"premium_fee":200000000,"price_per_kbyte":100000}],[2,{"fee":2000000,"price_per_kbyte":100000}],[3,{"fee":300000}],[4,{"membership_annual_fee":200000000,"membership_lifetime_fee":"20000000000"}],[5,{"fee":50000000}],[6,{"fee":50000000,"price_per_kbyte":100000}],[7,{"fee":2000000}],[8,{"fee":"10000000000"}],[9,{"fee":2000000}],[10,{"fee":2000000,"price_per_kbyte":100000}],[11,{"fee":2000000,"price_per_kbyte":100000}],[12,{"fee":100000}],[13,{"fee":100000}],[14,{"fee":100000}],[15,{"fee":2000000,"price_per_kbyte":100000}],[16,{"fee":0}],[17,{"fee":"50000000000"}],[18,{"fee":2000000}],[19,{"fee":2000000}],[20,{"fee":100000}],[21,{"fee":2000000}],[22,{"fee":500000000}],[23,{"fee":100000,"price_per_kbyte":100000}],[24,{"fee":100000}],[25,{}],[26,{"fee":2000000,"price_per_kbyte":100000}],[27,{"fee":500000,"price_per_output":500000}],[28,{"fee":500000,"price_per_output":500000}],[29,{"fee":500000}],[30,{"fee":100000,"fee_per_day":100000}],[31,{"fee":100000,"fee_per_kb":100000}],[32,{}],[33,{"fee":100000,"fee_per_day":100000}],[34,{}],[35,{"fee":50,"price_per_kbyte":100000}]],"scale":10000},"block_interval":3,"maintenance_interval":3600,"maintenance_skip_slots":3,"committee_proposal_review_period":3600,"maximum_transaction_size":2048,"maximum_block_size":2000000,"maximum_time_until_expiration":86400,"maximum_proposal_lifetime":2419200,"maximum_asset_whitelist_authorities":10,"maximum_asset_feed_publishers":10,"maximum_witness_count":1001,"maximum_committee_count":1001,"maximum_authority_membership":10,"reserve_percent_of_fee":0,"network_percent_of_fee":4000,"lifetime_referrer_percent_of_fee":1000,"cashback_vesting_period_seconds":604800,"cashback_vesting_threshold":10000000,"count_non_member_votes":true,"allow_non_member_whitelists":false,"witness_pay_per_block":23782344,"core_inflation_amount":23782344,"worker_budget_per_day":"500000000000","max_predicate_opcode":1,"fee_liquidation_threshold":10000000,"accounts_per_fee_scale":1000,"account_fee_scale_bitshifts":0,"max_authority_depth":2,"extensions":{}}}],"result":[0,{}],"block_num":3405386,"trx_in_block":0,"op_in_trx":0,"virtual_op":0},{"id":"1.8.1882","op":[0,{"fee":{"amount":5000000,"asset_id":"1.3.0"},"from":"1.2.22","to":"1.2.0","amount":{"amount":97000000,"asset_id":"1.3.0"},"extensions":[]}],"result":[0,{}],"block_num":3324201,"trx_in_block":0,"op_in_trx":0,"virtual_op":0},{"id":"1.8.1878","op":[10,{"fee":{"amount":2050097,"asset_id":"1.3.0"},"fee_paying_account":"1.2.22","expiration_time":"2020-01-16T02:00:00","proposed_ops":[{"op":[19,{"fee":{"amount":2000000,"asset_id":"1.3.0"},"new_parameters":{"current_fees":{"parameters":[[0,{"fee":5000000,"price_per_kbyte":100000}],[1,{"basic_fee":27000000,"premium_fee":200000000,"price_per_kbyte":100000}],[2,{"fee":2000000,"price_per_kbyte":100000}],[3,{"fee":300000}],[4,{"membership_annual_fee":200000000,"membership_lifetime_fee":"20000000000"}],[5,{"fee":50000000}],[6,{"fee":50000000,"price_per_kbyte":100000}],[7,{"fee":2000000}],[8,{"fee":"10000000000"}],[9,{"fee":2000000}],[10,{"fee":2000000,"price_per_kbyte":100000}],[11,{"fee":2000000,"price_per_kbyte":100000}],[12,{"fee":100000}],[13,{"fee":100000}],[14,{"fee":100000}],[15,{"fee":2000000,"price_per_kbyte":100000}],[16,{"fee":0}],[17,{"fee":"50000000000"}],[18,{"fee":2000000}],[19,{"fee":2000000}],[20,{"fee":100000}],[21,{"fee":2000000}],[22,{"fee":500000000}],[23,{"fee":100000,"price_per_kbyte":100000}],[24,{"fee":100000}],[25,{}],[26,{"fee":2000000,"price_per_kbyte":100000}],[27,{"fee":500000,"price_per_output":500000}],[28,{"fee":500000,"price_per_output":500000}],[29,{"fee":500000}],[30,{"fee":100000,"fee_per_day":100000}],[31,{"fee":100000,"fee_per_kb":100000}],[32,{}],[33,{"fee":100000,"fee_per_day":100000}],[34,{}],[35,{"fee":50,"price_per_kbyte":100000}]],"scale":10000},"block_interval":3,"maintenance_interval":3600,"maintenance_skip_slots":3,"committee_proposal_review_period":3600,"maximum_transaction_size":2048,"maximum_block_size":2000000,"maximum_time_until_expiration":86400,"maximum_proposal_lifetime":2419200,"maximum_asset_whitelist_authorities":10,"maximum_asset_feed_publishers":10,"maximum_witness_count":1001,"maximum_committee_count":1001,"maximum_authority_membership":10,"reserve_percent_of_fee":0,"network_percent_of_fee":4000,"lifetime_referrer_percent_of_fee":1000,"cashback_vesting_period_seconds":604800,"cashback_vesting_threshold":10000000,"count_non_member_votes":true,"allow_non_member_whitelists":false,"witness_pay_per_block":23782344,"core_inflation_amount":23782344,"worker_budget_per_day":"500000000000","max_predicate_opcode":1,"fee_liquidation_threshold":10000000,"accounts_per_fee_scale":1000,"account_fee_scale_bitshifts":0,"max_authority_depth":2,"extensions":{}}}]}],"review_period_seconds":3600,"extensions":[]}],"result":[1,"1.7.1"],"block_num":3323671,"trx_in_block":0,"op_in_trx":0,"virtual_op":0},{"id":"1.8.1013","op":[19,{"fee":{"amount":2000000,"asset_id":"1.3.0"},"new_parameters":{"current_fees":{"parameters":[[0,{"fee":5000000,"price_per_kbyte":100000}],[1,{"basic_fee":27000000,"premium_fee":200000000,"price_per_kbyte":100000}],[2,{"fee":2000000,"price_per_kbyte":100000}],[3,{"fee":300000}],[4,{"membership_annual_fee":200000000,"membership_lifetime_fee":"20000000000"}],[5,{"fee":50000000}],[6,{"fee":50000000,"price_per_kbyte":100000}],[7,{"fee":2000000}],[8,{"fee":"10000000000"}],[9,{"fee":2000000}],[10,{"fee":2000000,"price_per_kbyte":100000}],[11,{"fee":2000000,"price_per_kbyte":100000}],[12,{"fee":100000}],[13,{"fee":100000}],[14,{"fee":100000}],[15,{"fee":2000000,"price_per_kbyte":100000}],[16,{"fee":0}],[17,{"fee":"50000000000"}],[18,{"fee":2000000}],[19,{"fee":2000000}],[20,{"fee":100000}],[21,{"fee":2000000}],[22,{"fee":500000000}],[23,{"fee":100000,"price_per_kbyte":100000}],[24,{"fee":100000}],[25,{}],[26,{"fee":2000000,"price_per_kbyte":100000}],[27,{"fee":500000,"price_per_output":500000}],[28,{"fee":500000,"price_per_output":500000}],[29,{"fee":500000}],[30,{"fee":100000,"fee_per_day":100000}],[31,{"fee":100000,"fee_per_kb":100000}],[32,{}],[33,{"fee":100000,"fee_per_day":100000}],[34,{}],[35,{"fee":50,"price_per_kbyte":100000}]],"scale":10000},"block_interval":3,"maintenance_interval":300,"maintenance_skip_slots":3,"committee_proposal_review_period":3600,"maximum_transaction_size":2048,"maximum_block_size":2000000,"maximum_time_until_expiration":86400,"maximum_proposal_lifetime":2419200,"maximum_asset_whitelist_authorities":10,"maximum_asset_feed_publishers":10,"maximum_witness_count":1001,"maximum_committee_count":1001,"maximum_authority_membership":10,"reserve_percent_of_fee":0,"network_percent_of_fee":4000,"lifetime_referrer_percent_of_fee":1000,"cashback_vesting_period_seconds":7776000,"cashback_vesting_threshold":10000000,"count_non_member_votes":true,"allow_non_member_whitelists":false,"witness_pay_per_block":23782344,"core_inflation_amount":23782344,"worker_budget_per_day":"50000000000","max_predicate_opcode":1,"fee_liquidation_threshold":10000000,"accounts_per_fee_scale":1000,"account_fee_scale_bitshifts":0,"max_authority_depth":2,"extensions":{}}}],"result":[0,{}],"block_num":1289026,"trx_in_block":0,"op_in_trx":0,"virtual_op":0},{"id":"1.8.1012","op":[0,{"fee":{"amount":5000000,"asset_id":"1.3.0"},"from":"1.2.22","to":"1.2.0","amount":{"amount":3000000,"asset_id":"1.3.0"},"extensions":[]}],"result":[0,{}],"block_num":1287424,"trx_in_block":0,"op_in_trx":0,"virtual_op":0},{"id":"1.8.1010","op":[10,{"fee":{"amount":2050097,"asset_id":"1.3.0"},"fee_paying_account":"1.2.22","expiration_time":"2019-11-01T05:00:00","proposed_ops":[{"op":[19,{"fee":{"amount":2000000,"asset_id":"1.3.0"},"new_parameters":{"current_fees":{"parameters":[[0,{"fee":5000000,"price_per_kbyte":100000}],[1,{"basic_fee":27000000,"premium_fee":200000000,"price_per_kbyte":100000}],[2,{"fee":2000000,"price_per_kbyte":100000}],[3,{"fee":300000}],[4,{"membership_annual_fee":200000000,"membership_lifetime_fee":"20000000000"}],[5,{"fee":50000000}],[6,{"fee":50000000,"price_per_kbyte":100000}],[7,{"fee":2000000}],[8,{"fee":"10000000000"}],[9,{"fee":2000000}],[10,{"fee":2000000,"price_per_kbyte":100000}],[11,{"fee":2000000,"price_per_kbyte":100000}],[12,{"fee":100000}],[13,{"fee":100000}],[14,{"fee":100000}],[15,{"fee":2000000,"price_per_kbyte":100000}],[16,{"fee":0}],[17,{"fee":"50000000000"}],[18,{"fee":2000000}],[19,{"fee":2000000}],[20,{"fee":100000}],[21,{"fee":2000000}],[22,{"fee":500000000}],[23,{"fee":100000,"price_per_kbyte":100000}],[24,{"fee":100000}],[25,{}],[26,{"fee":2000000,"price_per_kbyte":100000}],[27,{"fee":500000,"price_per_output":500000}],[28,{"fee":500000,"price_per_output":500000}],[29,{"fee":500000}],[30,{"fee":100000,"fee_per_day":100000}],[31,{"fee":100000,"fee_per_kb":100000}],[32,{}],[33,{"fee":100000,"fee_per_day":100000}],[34,{}],[35,{"fee":50,"price_per_kbyte":100000}]],"scale":10000},"block_interval":3,"maintenance_interval":300,"maintenance_skip_slots":3,"committee_proposal_review_period":3600,"maximum_transaction_size":2048,"maximum_block_size":2000000,"maximum_time_until_expiration":86400,"maximum_proposal_lifetime":2419200,"maximum_asset_whitelist_authorities":10,"maximum_asset_feed_publishers":10,"maximum_witness_count":1001,"maximum_committee_count":1001,"maximum_authority_membership":10,"reserve_percent_of_fee":0,"network_percent_of_fee":4000,"lifetime_referrer_percent_of_fee":1000,"cashback_vesting_period_seconds":7776000,"cashback_vesting_threshold":10000000,"count_non_member_votes":true,"allow_non_member_whitelists":false,"witness_pay_per_block":23782344,"core_inflation_amount":23782344,"worker_budget_per_day":"50000000000","max_predicate_opcode":1,"fee_liquidation_threshold":10000000,"accounts_per_fee_scale":1000,"account_fee_scale_bitshifts":0,"max_authority_depth":2,"extensions":{}}}]}],"review_period_seconds":3600,"extensions":[]}],"result":[1,"1.7.0"],"block_num":1287147,"trx_in_block":0,"op_in_trx":0,"virtual_op":0}]}</code></pre>
