
func (me *TeacherTimeController) Save(c *gin.Context) {
	data, _ := ioutil.ReadAll(c.Request.Body)
	var r interface{}
	json.Unmarshal(data, &r)
	//r={
	//	"teacher_id":12,
	//	"start_date":"2018-09-09",
	//	"end_date":"2018-07-01",
	//  "total_time":{"1":[ 28800,30600 ],"2":[ 28800]}
	//}
	var teacherID int
	var startDate time.Time
	var endDate time.Time

	outSlice := make(map[int]string)

	if data, ok := r.(map[string]interface{}); ok {
		idInterface := data["teacher_id"]
		if v, ok := idInterface.(float64); ok {
			teacherID = int(v)
		}
		startDateInterface := data["start_date"]
		if v, ok := startDateInterface.(string); ok {
			startDate, _ = time.Parse("2006-01-02", v)
		}
		endDateInterface := data["end_date"]
		if v, ok := endDateInterface.(string); ok {
			endDate, _ = time.Parse("2006-01-02", v)
		}
		totalTimeInterface := data["total_time"]
		if weekData, ok := totalTimeInterface.(map[string]interface{}); ok {
			for k, v := range weekData {
				if TimeToTrans, ok := v.([]interface{}); ok {
					//week=[]interface
					i := utils.SecondToTotalTime(TimeToTrans)
					weekDay, _ := strconv.Atoi(k)
					week, result := service.NewTeacherTimeService().Save(teacherID, startDate, endDate, weekDay, i)
					if result == 0 {
						outSlice[week] = "插入成功"
					} else if result == 1 {
						outSlice[week] = "更新成功"
					} else {
						outSlice[week] = "有同学选课不能修改"
					}
				}
			}
		}
	}
	me.Success(c, outSlice)
}