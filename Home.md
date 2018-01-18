Welcome to the JusticeAI wiki!

# Completely Resetting Docker
1) ./cjl down
2) docker system prune
3) docker volume rm $(docker volume ls -q --filter dangling=true)
4) ./cjl build