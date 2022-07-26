Terraform провайдер для платформы DECORT с API версии 3.8.х и выше.
1. [Введение](https://github.com/rudecs/terraform-provider-decort/wiki/01.-Введение)
2. [Пример работы](https://github.com/rudecs/terraform-provider-decort/wiki/02.-Пример-работы)
3. [Обзор облачной платформы DECORT](https://github.com/rudecs/terraform-provider-decort/wiki/03.-Обзор-облачной-платформы-DECORT)
     - [Основные понятия](https://github.com/rudecs/terraform-provider-decort/wiki/03.-Обзор-облачной-платформы-DECORT#Основные-понятия)
     - [Способы авторизации](https://github.com/rudecs/terraform-provider-decort/wiki/03.-Обзор-облачной-платформы-DECORT#Способы-авторизации)
     - [Пользовательская и административная группы API](https://github.com/rudecs/terraform-provider-decort/wiki/03.-Обзор-облачной-платформы-DECORT#Пользовательская-и-административная-группы-api)
4. [Начало работы с terraform провайдером DECORT](https://github.com/rudecs/terraform-provider-decort/wiki/04.-Начало-работы-с-terraform-провайдером-DECORT)
     - [Установка Terraform провайдера DECORT](https://github.com/rudecs/terraform-provider-decort/wiki/04.01-Установка-Terraform-провайдера-DECORT)
     - [Инициализация Terraform провайдера DECORT](https://github.com/rudecs/terraform-provider-decort/wiki/04.02-Инициализация-Terraform-провайдера-DECORT)
     - [Переключение между группами API](https://github.com/rudecs/terraform-provider-decort/wiki/04.03-Переключение-между-группами-API)
     - [Получение gid или grid_id](https://github.com/rudecs/terraform-provider-decort/wiki/04.04-Получение-gid-или-grid_id)
5. [Работа с terraform](https://github.com/rudecs/terraform-provider-decort/wiki/05.-Работа-с-terraform)
     - [Импортирование ресурсов](https://github.com/rudecs/terraform-provider-decort/wiki/05.01-Импортирование-ресурсов)
     - [Работа с таймаутами](https://github.com/rudecs/terraform-provider-decort/wiki/05.02-Работа-с-таймаутами)
6. [Data source функции Terraform провайдера DECORT](https://github.com/rudecs/terraform-provider-decort/wiki/06.-Data-source-функции-Terraform-провайдера-DECORT)
     - [Пользовательская группа API](https://github.com/rudecs/terraform-provider-decort/wiki/06.01-Пользовательская-группа-API)
         - [**decort_resgroup**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.02-Data-функция-decort_resgroup-получение-информации-о-ресурсной-группе) - получение информации о ресурсной группе
         - [**decort_kvmvm**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.01-Data-функция-decort_kvmvm-получение-информации-о-виртуальной-машине-на-базе-KVM) - получение информации о виртуальной машине, созданной на базе системы виртуализации KVM.
         - [**decort_disk**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.03-Data-функция-decort_disk-получение-информации-о-диске) - получение информации о ресурсе хранения ("disk").
         - [**decort_vins**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.04-Data-функция-decort_vins-получение-информации-о-ViNS) - получение информации о виртуальном сетевом сегменте (Virtual Network Segment, "ViNS").
         - [**decort_account**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.05-Data-функция-decort_account-получение-информации-об-аккаунте) - получение информации об аккаунте
         - [**decort_image_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.06-Data-функция-decort_image_list-получение-информации-об-образах) - получение информации об образах (_image_)
         - [**decort_image**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.07-Data-функция-decort_image-получение-информации-об-образе) - получение информации об образе (_image_)
         - [**decort_locations_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.08-Data-функция-decort_locations_list-получение-списка-доступных-площадок) - получение списка доступных площадок (_gid/grid_id_)
         - [**decort_location_url**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.09-Data-функция-decort_location_url-получение-url-площадки) - получение url площадки
         - [**decort_image_list_stacks**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.10-Data-функция-decort_image_list_stacks-получение-информации-о-доступных-для-образа-stacks) - получение информации о доступном stacks по id образа
         - [**decort_snapshot_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.11-Data-функция-decort_snapshot_list-получение-информации-о-snapshots) - получение информации о snapshots
         - [**decort_rg_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.12-Data-функция-decort_rg_list-получение-информации-о-всех-ресурсных-группах) - получение информации о всех доступных ресурсных группах.
         - [**decort_disk_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.13-Data-функция-decort_disk_list-получение-информации-о-всех-дисках) - получение информации о всех доступных дисках
         - [**decort_vins_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.14-Data-функция-decort_vins_list-получение-информации-о-всех-виртуальных-сетях) - получение информации о всех доступных виртуальных сетях
         - [**decort_extnet_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.01.15-Data-функция-decort_extnet_list-получение-информации-о-всех-доступных-внешних-сетях) - получение информации о всех доступных внешних сетях
     - []()






     - [**decort_grid_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.08-Data-функция-decort_grid_list-получение-списков-доступных-платформ) - получение списка с информацией о доступных платформах, *необходимы права администратора*
     - [**decort_grid**](https://github.com/rudecs/terraform-provider-decort/wiki/06.09-Data-функция-decort_grid-получение-информации-о-grid) - получение информации о доступной платформе, *необходимы права администратора*
     - [**decort_sep**](https://github.com/rudecs/terraform-provider-decort/wiki/06.12-Data-функция-decort_sep-получение-информации-о-sep) - получение информации о sep, *необходимы права администратора*.
     - [**decort_sep_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.13-Data-функция-decort_sep_list-получение-информации-о-всех-sep) - получение информации обо всех доступных sep, *необходимы права администратора*.
     - [**decort_sep_config**](https://github.com/rudecs/terraform-provider-decort/wiki/06.14-Data-функция-decort_sep_config-получение-информации-о-конфигурации-sep) - получение информации о конфигурации sep, *необходимы права администратора*.
     - [**decort_sep_disk_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.15-Data-функция-decort_sep_disk_list-получение-информации-о-дисках,-используемых-sep) - получение информации о дисках, используемых sep, *необходимы права администратора*.
     - [**decort_sep_consumption**](https://github.com/rudecs/terraform-provider-decort/wiki/06.16-Data-функция-decort_sep_consumption-получение-информации-о-загрузке-sep) - получение информации о загрузке sep, *необходимы права администратора*.
     - [**decort_sep_pool**](https://github.com/rudecs/terraform-provider-decort/wiki/06.17-Data-функция-decort_sep_pool-получение-информации-о-pool-sep) - получение информации о pool sep, *необходимы права администратора*.
     - [**decort_pcidevice_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.18-Data-функция-decort_pcidevice_list-получение-информации-о-всех-pcidevice) - получение информации о всех доступных pcidevice, *необходимы права администратора*.
     - [**decort_pcidevice**](https://github.com/rudecs/terraform-provider-decort/wiki/06.19-Data-функция-decort_pcidevice-получение-информации-о-pcidevice) - получение информации о pcidevice, *необходимы права администратора*.
     - [**decort_vgpu**](https://github.com/rudecs/terraform-provider-decort/wiki/06.20-Data-функция-decort_vgpu-получение-информации-о-виртуальном-графическом-устройстве) - получение информации о виртуальном графическом устройстве, *необходимы права администратора*.




     - [**decort_extnet_default**](https://github.com/rudecs/terraform-provider-decort/wiki/06.25-Data-функция-decort_extnet_default-получение-информации-о-внешней-сети-по-умолчанию) - получение информации о доступной внешней сети, установленной по умолчанию.
     - [**decort_extnet_computes_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.26-Data-функция-decort_extnet_computes_list-получение-информации-о-вычислительных-ресурсах,-использующих-внешнюю-сеть) - получение информации о вычислительных мощностях, использующих внешнюю сеть.
     - [**decort_extnet**](https://github.com/rudecs/terraform-provider-decort/wiki/06.27-Data-функция-decort_extnet-получение-информации-о-внешней-сети) - получение информации о внешней сети.
     - [**decort_account_audits_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.28-Data-функция-decort_account_audits_list-получение-информации-о-запросах-аккаунта) - получение информации о запросах аккаунта.
     - [**decort_account_computes_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.29-Data-функция-decort_account_computes_list-получение-информации-об-используемых-аккаунтом-экземплярах-computes) - получение информации об используемых аккаунтом экземплярах computes.
     - [**decort_account_consumed_units**](https://github.com/rudecs/terraform-provider-decort/wiki/06.30-Data-функция-decort_account_consumed_units-получение-информации-об-используемых-ресурсах-аккаунта) - получение информации об используемых ресурсах аккаунта.
     - [**decort_account_consumed_units_by_type**](https://github.com/rudecs/terraform-provider-decort/wiki/06.31-Data-функция-decort_account_consumed_units_by_type-получение-информации-об-используемых-ресурсах-по-типу) - получение информации об используемых ресурсах аккаунта по типу.
     - [**decort_account_disks_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.32-Data-функция-decort_account_disks_list-получение-информации-об-используемых-аккаунтом-дисках) - получение информации об используемых аккаунтом дисках.
     - [**decort_account_flipgroups_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.33-Data-функция-decort_account_flipgroups_list-получение-информации-об-используемых-групп-с-плавающим-ip-адресом) - получение информации об используемых аккаунтом групп с плавающим ip-адресом.
     - [**decort_account_reserved_units**](https://github.com/rudecs/terraform-provider-decort/wiki/06.34-Data-функция-decort_account_reserved_units-получение-информации-о-зарезервированных-ресурсах-аккаунта) - получение информации о зарезервированных ресурсах аккаунта.
     - [**decort_account_rg_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.35-Data-функция-decort_account_rg_list-получение-информации-о-ресурсных-группах-аккаунта) - получение информации о ресурсных группах аккаунта.
     - [**decort_account_templates_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.36-Data-функция-decort_account_templates_list-получение-информации-о-шаблонах-аккаунта) - получение информации о шаблонах аккаунта.
     - [**decort_account_vins_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.37-Data-функция-decort_account_vins_list-получение-информации-о-всех-сетях-аккаунта) - получение информации о виртуальных сетях аккаунта.
     - [**decort_account_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.38-Data-функция-decort_account_list-получение-информации-о-всех-доступных-аккаунтах) - получение информации о всех доступных аккаунтах.
     - [**decort_account_deleted_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.39-Data-функция-decort_account_deleted_list-получение-информации-об-удаленных-аккаунтах) - получение информации о всех удаленных аккаунтах.
     - [**decort_account**](https://github.com/rudecs/terraform-provider-decort/wiki/06.40-Data-функция-decort_account-получение-информации-об-аккаунте) - получение информации об аккаунте.
     - [**decort_bservice_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.41-Data-функция-decort_bservice_list-получение-информации-о-всех-доступных-базовых-сервисах) - получение информации о всех базовых сервисах.
     - [**decort_bservice_deleted_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.42-Data-функция-decort_bservice_deleted_list-получение-информации-о-всех-удаленных-базовых-сервисах) - получение информации об удаленных базовых сервисах.
     - [**decort_bservice_snapshot_list**](https://github.com/rudecs/terraform-provider-decort/wiki/06.43-Data-функция-decort_bservice_snapshot_list-получение-информации-о-всех-доступных-снимках-состояния-сервиса) - получение информации о снимках состояния базовых сервисах.
     - [**decort_bservice**](https://github.com/rudecs/terraform-provider-decort/wiki/06.44-Data-функция-decort_bservice-получение-информации-о-базовом-сервисе) - получение информации о базовом сервисе.
     - [**decort_bservice_group**](https://github.com/rudecs/terraform-provider-decort/wiki/06.45-Data-функция-decort_bservice_group-получение-информации-о-вычислительной-группе-базового-сервиса) - получение информации о группе базового сервиса.
7. [Resource функции Terraform провайдера DECORT.](https://github.com/rudecs/terraform-provider-decort/wiki/07.-Resource-%D1%84%D1%83%D0%BD%D0%BA%D1%86%D0%B8%D0%B8-Terraform-%D0%BF%D1%80%D0%BE%D0%B2%D0%B0%D0%B9%D0%B4%D0%B5%D1%80%D0%B0-DECORT.)
     - [**decort_resgroup**](https://github.com/rudecs/terraform-provider-decort/wiki/07.01-Resource-функция-decort_resgroup-управление-ресурсными-группами) - управление ресурсными группами.
     - [**decort_kvmvm**](https://github.com/rudecs/terraform-provider-decort/wiki/07.02-Resource-функция-decort_kvmvm-управление-виртуальными-машинами-на-базе-KVM) - управление виртуальными серверами, создаваемыми на базе системы виртуализации KVM.
     - [**decort_disk**](https://github.com/rudecs/terraform-provider-decort/wiki/07.03-Resource-функция-decort_disk-управление-дисковыми-ресурсами) - управление дисковыми ресурсами.
     - [**decort_vins**](https://github.com/rudecs/terraform-provider-decort/wiki/07.04-Resource-функция-decort_vins-управление-виртуальными-сетевыми-сегментами) - управление виртуальными сетевыми сегментами.
     - [**decort_k8s**](https://github.com/rudecs/terraform-provider-decort/wiki/07.06-Resource-функция-decort_k8s-управление-кластером-kubernetes) - управление кластером
     - [**decort_k8s_wg**](https://github.com/rudecs/terraform-provider-decort/wiki/07.07-Resource-функция-decort_k8s_wg-управление-worker-groups-кластера) - управление worker group кластера
     - [**decort_image**](https://github.com/rudecs/terraform-provider-decort/wiki/07.08-Resource-функция-decort_image-управление-образом) - управление образом, *требуются права администратора*
     - [**decort_virtual_image**](https://github.com/rudecs/terraform-provider-decort/wiki/07.09-Resource-функция-decort_virtual_image-управление-виртуальным-образом) - управление виртуальным образом, *требуются права администратора*
     - [**decort_cdrom_image**](https://github.com/rudecs/terraform-provider-decort/wiki/07.10-Resource-функция-decort_cdrom_image-управление-cdrom-образом) - управление cdrom образом, *требуются права администратора*
     - [**decort_delete_images**](https://github.com/rudecs/terraform-provider-decort/wiki/07.11-Resource-функция-decort_delete_images-удаление-нескольких-образов) - удаление образов
     - [**decort_pfw**](https://github.com/rudecs/terraform-provider-decort/wiki/07.12--Resource-функция-decort_pfw-управление-правилами-трансляции-сетевых-портов-для-виртуальных-серверов) - управление правилами трансляции сетевых портов для виртуальных серверов.
     - [**decort_snapshot**](https://github.com/rudecs/terraform-provider-decort/wiki/07.05-Resource-функция-decort_snapshot-управление-снапшотами) - управление snapshot
     - [**decort_sep**](https://github.com/rudecs/terraform-provider-decort/wiki/07.14-Resource-функция-decort_sep-управление-sep) - управление sep, *необходимы права администратора*.
     - [**decort_sep_config**](https://github.com/rudecs/terraform-provider-decort/wiki/07.13-Resource-функция-decort_sep_config-управление-конфигурацией-sep) - управление конфигурацией sep, *необходимы права администратора*.
     - [**decort_pcidevice**](https://github.com/rudecs/terraform-provider-decort/wiki/07.15-Resource-функция-decort_pcidevice-управление-устройством) - управление pcidevice, *необходимы права администратора*.
     - [**decort_account**](https://github.com/rudecs/terraform-provider-decort/wiki/07.16-Resource-функция-decort_account-управление-аккаунтом) - управление аккаунтом.
     - [**decort_bservice**](https://github.com/rudecs/terraform-provider-decort/wiki/07.17-Resource-функция-decort_bservice-управление-базовым-сервисом) - управление базовым сервисом.
     - [**decort_bservice_group**](https://github.com/rudecs/terraform-provider-decort/wiki/07.18-Resource-функция-decort_bservice_group-управление-группой-базового-сервиса) - управление группой базового сервиса.
8. [Полезные советы.](https://github.com/rudecs/terraform-provider-decort/wiki/08.--%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D0%BE%D0%B2%D0%B5%D1%82%D1%8B.)
     - [Как хранить авторизационную информацию отдельно от tf-файла.](https://github.com/rudecs/terraform-provider-decort/wiki/08.--%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D0%BE%D0%B2%D0%B5%D1%82%D1%8B.#81-%D0%9A%D0%B0%D0%BA-%D1%85%D1%80%D0%B0%D0%BD%D0%B8%D1%82%D1%8C-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%83%D1%8E-%D0%B8%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D0%B8%D1%8E-%D0%BE%D1%82%D0%B4%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE-%D0%BE%D1%82-tf-%D1%84%D0%B0%D0%B9%D0%BB%D0%B0)
     - [Если Terraform провайдер DECORT жалуется на SSL сертификаты.](https://github.com/rudecs/terraform-provider-decort/wiki/08.--%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D0%BE%D0%B2%D0%B5%D1%82%D1%8B.#82-%D0%95%D1%81%D0%BB%D0%B8-terraform-%D0%BF%D1%80%D0%BE%D0%B2%D0%B0%D0%B9%D0%B4%D0%B5%D1%80-%D0%B6%D0%B0%D0%BB%D1%83%D0%B5%D1%82%D1%81%D1%8F-%D0%BD%D0%B0-ssl-%D1%81%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D1%8B)
     - [Настройка локального провайдера для работы с новыми версиями Terraform.](https://github.com/rudecs/terraform-provider-decort/wiki/08.--%D0%9F%D0%BE%D0%BB%D0%B5%D0%B7%D0%BD%D1%8B%D0%B5-%D1%81%D0%BE%D0%B2%D0%B5%D1%82%D1%8B.#83-%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE-%D0%BF%D1%80%D0%BE%D0%B2%D0%B0%D0%B9%D0%B4%D0%B5%D1%80%D0%B0-%D0%B4%D0%BB%D1%8F-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D1%81-%D0%BD%D0%BE%D0%B2%D1%8B%D0%BC%D0%B8-%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F%D0%BC%D0%B8-terraform)