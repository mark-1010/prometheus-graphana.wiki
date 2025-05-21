Welcome to the prometheus-graphana wiki!
1: Install Prometheus Natively in WSL
🔹 1. Download Prometheus
cd ~
curl -LO https://github.com/prometheus/prometheus/releases/latest/download/prometheus-*.linux-amd64.tar.gz

Or if you want a specific version (example: v2.48.0):

curl -LO https://github.com/prometheus/prometheus/releases/download/v2.48.0/prometheus-2.48.0.linux-amd64.tar.gz

🔹 2. Extract the Tarball

tar -xvzf prometheus-*.tar.gz
cd prometheus-*/

🔹 3. Run Prometheus

./prometheus --config.file=prometheus.yml

This starts Prometheus on http://localhost:9090.

    ✅ You can open localhost:9090 from your browser in Windows if WSL is properly configured.

🔹 4. Optional: Add to PATH

To make prometheus available globally:

sudo mv prometheus /usr/local/bin/
sudo mv promtool /usr/local/bin/


