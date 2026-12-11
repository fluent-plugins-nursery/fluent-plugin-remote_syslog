## 1.2.0

* Fix an exception when only `host_with_port` is set [#62](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/62)
* Point the gem homepage to fluent-plugins-nursery and add metadata links [#67](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/67)
* Support IPv6 addresses in `host_with_port`, such as `"[2001:db8::1]:514"`. IPv6 needs `protocol tcp` for now [#92](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/92)
* Use `port` when `host_with_port` has no port [#93](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/93)
* Add `use_event_time` to send the event time as the syslog timestamp [#94](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/94)
* Fix sending records when the formatter has `add_newline false` [#95](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/95)
* Stop sending messages to the local host when a placeholder in `host` or `host_with_port` expands to an empty string. Such a chunk now fails with `Fluent::UnrecoverableError` [#97](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/97)

## 1.1.0

* Up rake dependency version for CVE-2020-8130
* Support "warning" Severity in addition to "warn" [#51](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/51)
* Make `packet_size` option valid to UDP [#46](https://github.com/fluent-plugins-nursery/fluent-plugin-remote_syslog/pull/46)

## 1.0.0

* Support fluentd-0.14 or later features [#24](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/24)
* Support TCP and TLS protocol [#24](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/24)
* Not support fluentd-0.12.0 from this version

## 0.3.3

* Allow override "severity" or "facility" from records [#19](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/19)
* Change default port to 514 [#15](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/15)

## 0.3.2

* Rewrite plugin to make rewrite tag function work properly [#4](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/4)

## 0.3.1

* Fix errors in last release [#3](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/3)

## 0.3.0 (yanked)

* Integrate with `Fluent::Mixin::RewriteTagName` [#2](https://github.com/dlackty/fluent-plugin-remote_syslog/pull/2)

## 0.2.1

* Fix encoding issue

## 0.2.0

* Integrate with `Fluent::Mixin::PlainTextFormatter`
* **BREAKING**: Remove `key_name` config, use `output_data_type` instead

## 0.1.0

* Initial release
