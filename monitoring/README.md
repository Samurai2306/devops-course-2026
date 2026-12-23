# Мониторинг Ubuntu Server
На учебной VM с Docker Engine и Compose запустите docker compose config -q, затем docker compose up -d. Для cAdvisor нужен доступ к ресурсам хоста, используйте выделенную VM. Мониторинг слушает только loopback.

Пример туннеля с ноутбука для NAT VirtualBox

    ssh -i ~/.ssh/devops_vm -p 2222 -N -L 127.0.0.1:19090:127.0.0.1:9090 -L 127.0.0.1:13000:127.0.0.1:3000 devops@127.0.0.1

Откройте http://127.0.0.1:19090/targets и http://127.0.0.1:13000. При первом входе смените пароль администратора. Импортируйте dashboard.json. Источник prometheus-lab создаётся автоматически. Остановка с сохранением томов выполняется командой docker compose down.
