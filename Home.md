package main
import(
    "fmt"
    "strconv"
    "regexp"
    "strings"
    "io/ioutil"
    "os"
    "log"
    )

func main(){
    // str := []string{
    //     "a1brewf333m0",
    //     "1sev3n0",
    //     "aaa1aaa iii90",
    // }
    
    name := "\Users\n27167\OneDrive - NGC\Documents\Advent of Code\puzzle1.txt"
    
    lines := ReadFile(name)
    val := GetNumsFromStr(lines)
    add := GetSum(val)
    
    
    fmt.Printf("output nums: %s\n", val)
    fmt.Printf("\nfinal sum: %v\n", add)
}

func ReadFile(name string) []string{
    f, err := os.Open(name)
    if err != nil{
        log.Fatal(err)
    }
    
    defer f.Close()
    
    byteValue, _ := ioutil.ReadAll(f)
    temp := string(byteValue)
    lines := strings.Split(temp, "\n")
    
    return lines
}

func GetNumsFromStr(str []string) []string {
    output := []string{}
    
    for _, s := range str{
        temp := regexp.MustCompile("[0-9]+")
        nums := temp.FindAllString(s, -1)
        
        if len(nums) > 1 {
         whole := strings.Join(nums, "")
         first := string(whole[0])
         last := string(whole[len(whole)-1])
         final := first + last
         output = append(output, final)
         continue
         
         if len(nums) == 1 {
             duplicateNum := nums[0] + nums[0]
             output = append(output, duplicateNum)
             continue
         }
        }
    }
    return output
}

func GetSum(val []string) int{
    sum := 0
    for _, v := range val{
        conv, _ := strconv.Atoi(v)
        sum += conv
    }
    return sum
}