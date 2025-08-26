# Ejercicio 1 y 2

class Vehiculo {
  String modelo;
  String marca;
  int fecha;
  
  Vehiculo ({
    required this.modelo,
    required this.marca,
    required this.fecha,
  });
  
  void presentarse(){
    print('El modelo del carro es: $modelo, marca: $marca y el año es: $fecha');
  }
}

class Auto extends Vehiculo{
  String combustible;
  Auto ({
    required String modelo,
    required String marca,
    required int fecha,
    required this.combustible,
  }) : super(modelo: modelo, marca: marca, fecha: fecha);
  
  Auto.electrico({
    required String modelo,
    required String marca,
    required int fecha,
  }) : combustible = 'Eléctrico',
       super(modelo: modelo, marca: marca, fecha: fecha);
    
  @override
  void presentarse(){
    print('El modelo del carro es: $modelo, marca: $marca y el año es: $fecha, usa combustible: $combustible');
  }
}

void main(){
  final vehiculo = Vehiculo(modelo: 'Carroo', marca: 'Audi', fecha: 2010 );
  vehiculo.presentarse();
  
  final vehiculo2 = Auto(modelo: 'Carritoo', marca: 'BMW', fecha: 2005, combustible: 'el mejor' );
  vehiculo2.presentarse();
  
  final vehiculo3 = Auto.electrico(modelo: 'Model S', marca: 'Tesla', fecha: 2022);
  vehiculo3.presentarse();
}



# Ejercicio 3

abstract class Empleado {
  String nombre;
  String apellido;
  int edad;
  double sueldo;
  
  Empleado({
    required this.nombre,
    required this.apellido,
    required this.edad,
    required this.sueldo,
  });
  
  double bonificacion();
  
  void presentarse() {
    print('Hola, soy $nombre $apellido, tengo $edad años y mi sueldo es \$${sueldo.toStringAsFixed(2)}');
  }
}

class Gerente extends Empleado {
  Gerente({
    required String nombre,
    required String apellido,
    required int edad,
    required double sueldo,
  }) : super(nombre: nombre, apellido: apellido, edad: edad, sueldo: sueldo);
  
  @override
  double bonificacion() {
    return sueldo * 0.20;
  }
  
  @override
  void presentarse() {
    super.presentarse();
    print('Soy gerente y mi bonificación es \$${bonificacion().toStringAsFixed(2)}');
  }
}

class Operario extends Empleado {
  Operario({
    required String nombre,
    required String apellido,
    required int edad,
    required double sueldo,
  }) : super(nombre: nombre, apellido: apellido, edad: edad, sueldo: sueldo);
  
  @override
  double bonificacion() {
    return sueldo * 0.10;
  }
  
  @override
  void presentarse() {
    super.presentarse();
    print('Soy operario y mi bonificación es \$${bonificacion().toStringAsFixed(2)}');
  }
}

void main() {
  final gerente = Gerente(nombre: 'Carlos', apellido: 'Pérez', edad: 45, sueldo: 5000);
  gerente.presentarse();
  
  final operario = Operario(nombre: 'Ana', apellido: 'Gómez', edad: 30, sueldo: 3000);
  operario.presentarse();
}


