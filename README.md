# Previs-o-do-tempo-tela
import 'package:flutter/material.dart';

void main() {
  runApp(const PrevisaoTempoApp());
}

class PrevisaoTempoApp extends StatelessWidget {
  const PrevisaoTempoApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Previsão do Tempo',
      home: Scaffold(
        backgroundColor: Colors.lightGreen[50],
        appBar: AppBar(
          title: const Text(
            'Previsão do Tempo de Fraiburgo',
            style: TextStyle(color: Colors.black),
          ),
          backgroundColor: Colors.orange,
        ),
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Icon(Icons.wb_sunny, size: 100, color: Colors.orange),
              const SizedBox(height: 16),
              const Text(
                '18°C',
                style: TextStyle(
                  fontSize: 48,
                  fontWeight: FontWeight.bold,
                  color: Colors.black87,
                ),
              ),
              const SizedBox(height: 4),
              const Text(
                'Fraiburgo - SC',
                style: TextStyle(fontSize: 18, color: Colors.grey),
              ),
              const SizedBox(height: 28),
              linhaInfo(Icons.water_drop, 'Umidade: 65%'),
              const SizedBox(height: 10),
              linhaInfo(Icons.air, 'Vento: 12 km/h'),
              const SizedBox(height: 10),
              linhaInfo(Icons.thermostat, 'Sensação: 30°C'),
            ],
          ),
        ),
      ),
    );
  }

  Widget linhaInfo(IconData icone, String texto) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        Icon(icone, size: 20, color: Colors.blue),
        const SizedBox(width: 8),
        Text(
          texto,
          style: const TextStyle(fontSize: 16, color: Colors.black87),
        ),
      ],
    );
  }
}
