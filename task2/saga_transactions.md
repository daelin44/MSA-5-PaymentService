| Исходное состояние | Переходное состояние | Событие (Триггер) | Описание |
| :-: | :- | :- | :- |
| - (Старт) | CREATED | PAYMENT_INITIATED | Создание сессии платежа в PostgreSQL для обеспечения идемпотентности. |
| CREATED | FUNDS_CAPTURED | CAPTURE_SUCCESS | Успешное списание/холдирование средств на карте пользователя через платежный шлюз. |
| CREATED | FAILED | CAPTURE_FAILED | Ошибка на стороне банка/шлюза (недостаточно средств, отказ эмитента). Конечное состояние. |
| FUNDS_CAPTURED | FRAUD_CHECKING | START_FRAUD_CHECK | Передача транзакции на анализ в FraudCheck Service. |
| FRAUD_CHECKING | FUNDS_TRANSFERRING | FRAUD_APPROVED | Мгновенный автоматический апрув от антифрода. |
| FRAUD_CHECKING | REFUNDING | FRAUD_REJECTED | Мгновенный автоматический реджект (запуск автокомпенсации). |
| FRAUD_CHECKING | MANUAL_REVIEW | FRAUD_MANUAL_REQUIRED | Транзакция направлена на рассмотрение оператору безопасности. |
| MANUAL_REVIEW | REFUNDING | USER_CANCELLED | Клиент самостоятельно отменил платеж в интерфейсе во время ожидания проверки. |
| MANUAL_REVIEW | FUNDS_TRANSFERRING | MANUAL_APPROVE | Оператор безопасности вручную одобрил транзакцию. |
| MANUAL_REVIEW | FUNDS_TRANSFERRING | CUTOFF_TIMEOUT | Истекли 20 минут ожидания оператора. Транзакция проводится автоматически по правилу cut-off. |
| MANUAL_REVIEW | REFUNDING | MANUAL_REJECT | Оператор безопасности вручную отклонил транзакцию. |
| FUNDS_TRANSFERRING | NOTIFYING_SUCCESS | TRANSFER_SUCCESS | Деньги успешно переведены контрагенту. Инициирована отправка уведомления об успешной оплате. |
| FUNDS_TRANSFERRING | REFUNDING | TRANSFER_FAILED | Технический сбой при переводе контрагенту (запуск автокомпенсации). |
| REFUNDING | NOTIFYING_REJECT | REFUND_SUCCESS (после фрода) | Средства успешно возвращены клиенту (отказ системы). Инициирована отправка уведомления о возврате. |
| REFUNDING | NOTIFYING_CANCEL | REFUND_SUCCESS (после отмены юзером) | Средства успешно возвращены клиенту (отмена пользователем). Инициирована отправка уведомления об отмене. |
| NOTIFYING_SUCCESS | COMPLETED | NOTIFICATION_SENT | Уведомление доставлено. Деньги у контрагента. Конечное успешное состояние. |
| NOTIFYING_REJECT | REJECTED_AND_REFUNDED | NOTIFICATION_SENT | Уведомление доставлено. Транзакция отклонена системой, деньги возвращены. Конечное состояние. |
| NOTIFYING_CANCEL | CANCELLED_BY_USER | NOTIFICATION_SENT | Уведомление доставлено. Транзакция отменена пользователем, деньги возвращены. Конечное состояние. |
| COMPLETED | POST_FACTUM_REFUNDING | POST_FACTUM_FRAUD_DETECTED | Антифрод выявил мошенничество пост-фактум (после успешного завершения платежа). |
| POST_FACTUM_REFUNDING | NOTIFYING_POST_FACTUM | REFUND_SUCCESS | Чарджбэк/возврат по завершенному платежу выполнен. Инициирована отправка уведомления. |
| NOTIFYING_POST_FACTUM | REFUNDED_POST_FACTUM | NOTIFICATION_SENT | Уведомление о пост-фактум возврате доставлено. Конечное состояние. |