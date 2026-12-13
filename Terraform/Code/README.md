
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

# Nginx Docker Image
resource "docker_image" "nginx" {
  name         = "nginx:alpine"
  keep_locally = true
}

# Nginx Container
resource "docker_container" "nginx" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8080
  }
}

# Python Docker Image
resource "docker_image" "python" {
  name         = "python:3.12-slim"
  keep_locally = true
}

# Python Container
resource "docker_container" "python" {
  name  = "terraform-python"
  image = docker_image.python.image_id

  command = ["python", "-m", "http.server", "8000"]

  ports {
    internal = 8000
    external = 8081
  }
}
