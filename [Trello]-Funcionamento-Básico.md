# Descrição

A idéia básica do funcionamento da sincronia seria a seguinte :

1. Cada alteração feita pelo RH no cadastro de funcionários geraria uma notificação assíncrona.
2. Essa notificação conteria informações a respeito da tabela e do registro que foi modificado.
3. A parte do cliente capturaria essa notificação com essas informações e faria a atualização do registro específico no LDAP.

Dessa maneira, ao invés de rodarmos de tempos em tempos a sincronia de todos os registros, estaríamos atualizando em tempo real apenas os registros que foram alterados, evitando assim grandes processamentos e grande uso de recurso dos servidores.