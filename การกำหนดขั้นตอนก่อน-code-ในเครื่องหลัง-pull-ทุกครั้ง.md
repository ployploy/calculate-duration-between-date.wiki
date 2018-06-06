set ค่าใน command ดังนี้ 
>> export GOPATH=$(pwd)


>> go install **packagename**


>> go build -o ./bin/**namefileinbin** **packagename**


แต่เวลาที่จะ run ต้องเรียกใช้จาก main ดังนั้นต้องset "go build -o ./bin/main main" ทุกครั้ง


>> ./bin/main เพื่อทดสอบดูผลลัพธ์
