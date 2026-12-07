# Examen Final Cloud Computing — IaC con CloudFormation y GitHub Actions

Infraestructura de CloudComputing Electiva S.A. creada con CloudFormation y desplegada desde GitHub Actions.

## Integrantes

| Integrante | Código | Responsable de |
|---|---|---|
| Leonardo Geney | 0192210 | s3.yml, iam.yml, ec2.yml, deploy.yml |
| Jesús Ojeda | 0192136 | security.yml, alb-asg.yml, automation.yml, destroy.yml |

## Estructura

- `.github/workflows/deploy.yml`: crea los 6 stacks en orden (solo desde main)
- `.github/workflows/destroy.yml`: borra los 6 stacks en orden inverso (manual)
- `templates/`: s3.yml, iam.yml, security.yml, ec2.yml, alb-asg.yml, automation.yml
- `web/`: la aplicación que se sube a S3 como app/app.zip

## Flujo de trabajo

feature/* → Pull Request a develop (1 aprobación del otro integrante) → Pull Request a main → deploy.yml
