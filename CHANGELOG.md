# Changelog
All notable changes to this chart will be documented in this file.

## [1.9.0] - 2026-12-23
- app.persistentVolumeClaimRetentionPolicy для StatefulSet (whenScaled/whenDeleted; рендерится только если задан).
- initContainers: restartPolicy (Always — нативный sidecar, работает рядом с основным контейнером и останавливается после него), ports, startupProbe, readinessProbe, livenessProbe, lifecycle.
- app.containerName: имя основного контейнера (по умолчанию universal.fullname, как раньше).

## [1.8.0] - 2026-11-23
- jobs: одноразовые Job (миграции, seed, импорт), опционально Argo CD hook (hook, hookDeletePolicy, syncWave). По умолчанию наследуют настройки пода app: образ, serviceAccount, podAnnotations (Vault), securityContext, размещение, imagePullSecrets, env/envFrom (inheritPod: false отключает). files: ConfigMap с файлами, монтируется в filesMountPath (по умолчанию /config). Pod Job не получает selector labels приложения.

## [1.7.0] - 2026-11-06
- app.priorityClassName (рендерится только если задан).

## [1.6.0] - 2026-11-02
- app: runtimeClassName, automountServiceAccountToken, enableServiceLinks, terminationGracePeriodSeconds (рендерятся только если заданы).
- app.lifecycle для основного контейнера.
- app.updateStrategy для StatefulSet.
- extraObjects для произвольных манифестов.
- fix: serviceAccount.automountServiceAccountToken: false больше не превращается в true.

## [1.5.1] - 2026-06-04
- добавлен ingressroute + рефактор values для ingress.

## [1.4.3] - 2026-06-02
- исправление кол-ва реплик при значении 0.

## [1.4.2] - 2026-05-29
- добавление labels для ingress.

## [1.4.1] - 2026-04-30
- добавление дополнительной логики для initContainers.

## [1.4.1] - 2026-04-30
- добавление дополнительной логики для initContainers.

## [1.4.0] - 2026-04-30
- добавление initContainers.

## [1.3.2] - 2026-03-23
- уникальное имя для crb.

## [1.3.1] - 2026-02-18
- логика использование общего .app.commonPort;
- логика универсальноя части с пробами.

## [1.3.0] - 2026-02-18
- доработка ingress.

## [1.2.0] - 2026-02-06
- добавлена поддержка HPA;
- добавлена поддержа Open Telemetry переменных.

## [1.1.0] - 2025-09-26
- тегирование версии для фиксации изменений.
