# Networking Client
Pasta resposável por armazenar configurações de API, como endpoints de seguem um protocolo genérico. Além disso, tem um HTTPClient com um método `get` genérico, que uso de diferentes formas na camada `Worker`

# Core Data Client
Basicamente, nessa pasta são armazenadas as entidades do core data e também o CoreDataManager, uma struct com métodos de `fetch`, para consultar entidades e `save`, para salvar novas entidades

# Scenes
Responsável por organizar as telas do aplicativo, no caso, esse app tem duas telas, então `scenes` possui dois módulos, cada módulo, ou cada tela, tem o seu próprio VIP
