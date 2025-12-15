# Troubleshooting

## Backend no responde
- Confirmar contenedores: docker-compose ps
- Revisar logs: docker-compose logs -f
- Confirmar puerto: http://localhost:8000

## Error de autenticación (401)
- Verificar credenciales de seeders (usuarios de prueba)
- Confirmar que JWT esté configurado y que el frontend use el token actualizado

## Desktop no levanta
- Confirmar Node/npm instalados
- Borrar node_modules y reinstalar:
  rm -rf node_modules
  npm install
