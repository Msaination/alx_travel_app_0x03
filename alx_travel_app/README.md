Setting Up Background Jobs for Email Notifications 
Overview

This task focuses on enhancing the alx_travel_app project by implementing asynchronous background processing using Celery with RabbitMQ as the message broker. The main feature added is an email notification system that sends booking confirmations without blocking the main request-response cycle. This ensures improved performance and a better user experience.